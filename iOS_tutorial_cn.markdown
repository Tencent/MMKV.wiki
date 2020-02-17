# MMKV for iOS/macOS
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Win32 / POSIX 平台，一并开源。

## 使用指南
MMKV 可以直接使用，所有变更立即生效，无需调用 `synchronize` 之类的函数。

### 初始化 MMKV
* 在 App 启动时初始化 MMKV（设定 MMKV 的根目录），例如在`-[MyApp application: didFinishLaunchingWithOptions:]`里：

    ```objective-c
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        // init MMKV in the main thread
        [MMKV initializeMMKV:nil];

        //...
        return YES;
    }
    ```

### CRUD 操作
* MMKV 提供一个**全局的实例**，可以直接使用：

    ```objective-c
    MMKV* mmkv = [MMKV defaultMMKV];
    
    [mmkv setBool:YES forKey:@"bool"];
    NSLog(@"bool:%d", [mmkv getBoolForKey:@"bool"]);
    
    [mmkv setInt32:-1024 forKey:@"int32"];
    NSLog(@"int32:%d", [mmkv getInt32ForKey:@"int32"]);
    
    [mmkv setInt64:std::numeric_limits<int64_t>::min() forKey:@"int64"];
    NSLog(@"int64:%lld", [mmkv getInt64ForKey:@"int64"]);
    
    [mmkv setFloat:-3.1415926 forKey:@"float"];
    NSLog(@"float:%f", [mmkv getFloatForKey:@"float"]);
    
    [mmkv setString:@"hello, mmkv" forKey:@"string"];
    NSLog(@"string:%@", [mmkv getStringForKey:@"string"]);
    
    [mmkv setDateorKey:@"date"];
    NSLog(@"date:%@", [mmkv getDateForKey:@"date"]);
    
    NSData *data = [@"hello, mmkv again and again" dataUsingEncoding:NSUTF8StringEncoding];
    [mmkv setDataForKey:@"data"];
    data = [mmkv getDataForKey:@"data"];
NSLog(@"data:%@", [[NSString alloc] initWithData:data encoding:NSUTF8StringEncoding]);

    NSDictionary *dic = @{@"key1" : @"value1",
                          @"key2" : @(2)};
    [mmkv setObject:dic forKey:@"dictionary"];
    dic = [mmkv getObjectOfClass:[NSDictionary class] forKey:@"dictionary"];
    NSLog(@"dictionary:%@", dic);

    ```

    可以看到，MMKV 在使用上还是比较简单的。

* 如果不同业务需要**区别存储**，也可以单独创建自己的实例：

    ```objective-c
    MMKV* mmkv = [MMKV mmkvWithID:@"MyID"];
    [mmkv setBool:NO forKey:@"bool"];
    ```
* **删除、枚举**：

    ```objective-c
    MMKV *mmkv = [MMKV defaultMMKV];
    
    [mmkv removeValueForKey:@"bool"];
    [mmkv removeValuesForKeys:@[@"int32", @"int64"]];
    
    BOOL hasBool = [mmkv containsKey:@"bool"];
        
    [mmkv enumerateKeys:^(NSString *key, BOOL *stop) {
        if ([key isEqualToString:@"string"]) {
            NSString *value = [mmkv getStringForKey:key];
            NSLog(@"%@ = %@", key, value);
            *stop = YES;
        }
    }];
    
    // delete everything
    [mmkv clearAll];
    ```

### 支持的数据类型
* 支持以下 C/C++ 语语言基础类型：
  - `bool, int32, int64, uint32, uint64, float, double`
* 支持以下 Objective-C 类型：
  - `NSString, NSData, NSDate`
* 支持实现了`<NSCoding>`协议的任何类型。

### NSUserDefaults 迁移
* MMKV 提供了 `-[MMKV migrateFromUserDefaults:]` 函数，可以比较方便地迁移数据过来。

    ```objective-c
    auto userDefault = [[NSUserDefaults alloc] initWithSuiteName:@"myDefault"];
    auto mmkv = [MMKV mmkvWithID:@"testImportNSUserDefaults"];
    [mmkv migrateFromUserDefaults:userDefault];
    // delete keys & values from userDefault when you're done
    ```

## iOS 进阶
MMKV 有一些高级设置，可以使得更符合你的需求。

### 日志
* MMKV 默认将日志打印到 console，对线上问题的解决很不便。你可以在 App 启动时接收转发 MMKV 的日志。实现`MMKVHandler`协议，添加类似下面的代码：

    ```objective-c
    - (void)mmkvLogWithLevel:(MMKVLogLevel)level file:(const char *)file line:(int)line func:(const char *)funcname message:(NSString *)message {
        const char *levelDesc = nullptr;
        switch (level) {
            case MMKVLogDebug:
                levelDesc = "D";
                break;
                case MMKVLogInfo:
                levelDesc = "I";
                break;
            case MMKVLogWarning:
                levelDesc = "W";
                break;
            case MMKVLogError:
                levelDesc = "E";
                break;
            default:
                levelDesc = "N";
                break;
        }
        // use your own logging tool
        //NSLog(@"[%s] <%s:%d::%s> %@", levelDesc, file, line, funcname, message);
    }
    ```
  至于使用哪个客户端日志组件，我们推荐使用 [xlog](https://github.com/Tencent/mars#xlog-init-4)，同样也是开源自微信团队。

* 如果你不希望 MMKV 打印日志，你可以一劳永逸地关掉它（虽然我们强烈不建议你这么做）。  

    ```objective-c
    [MMKV setLogLevel:MMKVLogNone];
    ```

### 数据恢复
* 在 crc 校验失败，或者文件长度不对的时候，MMKV 默认会丢弃所有数据。你可以让 MMKV 恢复数据。要注意的是修复率无法保证，而且可能修复出奇怪的 key-value。同样地也是实现`MMKVHandler`协议，添加以下代码：

    ```objective-c
    - (MMKVRecoverStrategic)onMMKVCRCCheckFail:(NSString *)mmapID {
        return MMKVOnErrorRecover;
    }

    - (MMKVRecoverStrategic)onMMKVFileLengthError:(NSString *)mmapID {
        return MMKVOnErrorRecover;
    }
    ```

### 自定义根目录
* MMKV 默认把文件存放在`$(Documents)/mmkv/`目录。你可以在 App 启动时自定义根目录：

    ```objective-c
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSLibraryDirectory, NSUserDomainMask, YES);
    auto libraryPath = (NSString *) [paths firstObject];
    auto rootDir = [libraryPath stringByAppendingPathComponent:@"mmkv_2"];
    [MMKV setMMKVBasePath:rootDir];
    ```

* MMKV 甚至支持自定义某个文件的目录：

    ```objective-c
    auto path = [MMKV mmkvBasePath];
    path = [path stringByDeletingLastPathComponent];
    path = [path stringByAppendingPathComponent:@"mmkv_3"];
    auto mmkv = [MMKV mmkvWithID:@"test/case1" relativePath:path];
    ```

### 加密
* MMKV 默认明文存储所有 key-value，依赖 iOS 系统的沙盒机制保证文件加密。如果你担心信息泄露，你可以选择加密 MMKV。

    ```objective-c
	NSData *cryptKey = [@"My-Encrypt-Key" dataUsingEncoding:NSUTF8StringEncoding];
	auto mmkv = [MMKV mmkvWithID:@"MyID" cryptKey:cryptKey];
    ```
* 你可以更改密钥，也可以将一个加密 MMKV 改成明文，或者反过来。

    ```objective-c
	NSString *mmapID = @"testAES_reKey";
	// an unencrypted MMKV instance
	MMKV *kv = [MMKV mmkvWithID:mmapID cryptKey:nullptr];
	
	NSData *key_1 = [@"Key_seq_1" dataUsingEncoding:NSUTF8StringEncoding];
	// change from unencrypted to encrypted
	[kv reKey:key_1];

	NSData *key_2 = [@"Key_seq_2" dataUsingEncoding:NSUTF8StringEncoding];
	// change encryption key
	[kv reKey:key_2];

	// change from encrypted to unencrypted
	[kv reKey:nullptr];
    ```

## 下一步
* [MMKV 原理](design)
* [iOS 性能对比](iOS_benchmark_cn)
