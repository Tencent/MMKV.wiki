# MMKV for iOS/macOS
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Windows / POSIX / HarmonyOS NEXT 平台，一并开源。

## iOS/macOS 进阶
MMKV 有一些高级设置，可以使得更符合你的需求。

### 日志
* MMKV 默认将日志打印到 console，对线上问题的解决很不便。你可以在 App 启动时接收转发 MMKV 的日志。实现`MMKVHandler`协议，并在初始化时传入 handler：

    ```objective-c
    @interface MyHandler : NSObject <MMKVHandler>
    @end

    @implementation MyHandler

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

    @end

    // 在 App 启动时
    MyHandler *handler = [[MyHandler alloc] init];
    [MMKV initializeMMKV:nil logLevel:MMKVLogInfo handler:handler];
    ```
  至于使用哪个客户端日志组件，我们推荐使用 [xlog](https://github.com/Tencent/mars#xlog-init-4)，同样也是开源自微信团队。

* 如果你不希望 MMKV 打印日志，你可以在 MMKV 初始化时一劳永逸地关掉它（虽然我们强烈不建议你这么做）。  
  **注意：**除非有**非常强烈的证据**表明MMKV的日志拖慢了App的速度，你不应该关掉日志。没有日志，日后万一用户有问题，将无法跟进。 

    ```objective-c
    [MMKV initializeMMKV:nil logLevel:MMKVLogNone];
    ```

### 数据恢复
* 在 crc 校验失败，或者文件长度不对的时候，MMKV 默认会丢弃所有数据。你可以让 MMKV 恢复数据。要注意的是修复率无法保证，而且可能修复出奇怪的 key-value。同样地也是实现`MMKVHandler`协议，添加错误处理回调：

    ```objective-c
    - (MMKVRecoverStrategic)onMMKVCRCCheckFail:(NSString *)mmapID {
        return MMKVOnErrorRecover;
    }

    - (MMKVRecoverStrategic)onMMKVFileLengthError:(NSString *)mmapID {
        return MMKVOnErrorRecover;
    }
    ```

### 内容变更通知
* 你可以在 MMKV 实例的内容被其他进程修改时收到通知，或在内容加载成功时收到通知。实现以下可选的 `MMKVHandler` 回调：

    ```objective-c
    - (void)onMMKVContentChange:(NSString *)mmapID {
        NSLog(@"内容被其他进程修改: %@", mmapID);
    }

    - (void)onMMKVContentLoadSuccessfully:(NSString *)mmapID {
        NSLog(@"内容加载成功: %@", mmapID);
    }
    ```

### 自定义根目录
* MMKV 默认把文件存放在`$(Documents)/mmkv/`目录。你可以在 MMKV 初始化时自定义根目录：

    ```objective-c
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSLibraryDirectory, NSUserDomainMask, YES);
    auto libraryPath = (NSString *) [paths firstObject];
    auto rootDir = [libraryPath stringByAppendingPathComponent:@"mmkv_2"];
    [MMKV initializeMMKV:rootDir];
    ```

* MMKV 甚至支持自定义某个文件的目录：

    ```objective-c
    auto path = [MMKV mmkvBasePath];
    path = [path stringByDeletingLastPathComponent];
    path = [path stringByAppendingPathComponent:@"mmkv_3"];
    auto mmkv = [MMKV mmkvWithID:@"test/case1" rootPath:path];
    ```

### 加密
* MMKV 默认明文存储所有 key-value，依赖 iOS/macOS 系统的沙盒机制保证文件加密。如果你担心信息泄露，你可以选择加密 MMKV。MMKV 支持 **AES CFB-128** 和 **AES CFB-256** 两种加密方式。密钥长度决定算法：16 字节以内使用 AES-128，更长的密钥（或显式传入 `aes256:YES`）使用 AES-256。MMKV 支持 **AES CFB-128** 和 **AES CFB-256** 两种加密方式。密钥长度决定算法：16 字节以内使用 AES-128，更长的密钥（或显式传入 `aes256:YES`）使用 AES-256。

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
	// change from unencrypted to encrypted with AES-128 key length
	[kv reKey:key_1];

	NSData *key_2 = [@"Key_Seq_Very_Looooooooong" dataUsingEncoding:NSUTF8StringEncoding];
	// change encryption key with AES-256 key length
	[kv reKey:key_2 aes256:YES];

	// change from encrypted to unencrypted
	[kv reKey:nullptr];
    ```

### 自动清理
* MMKV 默认缓存所有访问过的 MMKV 实例， 并在收到 memory warning 的时候清理他们的内部缓存。不过 MMKV 不会彻底销毁他们，除非手工调用 `-[MMKV close]`。你可以在 MMKV 初始化后调用 `+[MMKV enableAutoCleanUp:]` 开启 **自动清理逻辑**:

    ```objective-c
    // auto clean up instances that not been accessed in 10 minutes
    [MMKV enableAutoCleanUp:10];
    ```

### 备份 & 恢复

* MMKV 提供了备份和恢复接口，可用于备份数据到其他目录，并稍后恢复原有数据。

    ```objective-c
    auto parentPath = [[MMKV mmkvBasePath] stringByDeletingLastPathComponent];
    auto dstPath = [parentPath stringByAppendingPathComponent:@"mmkv_backup"];
    auto rootPath = [parentPath stringByAppendingPathComponent:@"mmkv_2"];

    // backup one instance (from customize root path)
    auto ret = [MMKV backupOneMMKV:mmapID rootPath:rootPath toDirectory:dstPath];
    // backup all instances
    auto count = [MMKV backupAll:nil toDirectory:dstPath];

    // restore one instance (to customize root path)
    ret = [MMKV backupOneMMKV:mmapID rootPath:rootPath toDirectory:dstPath];
    // restore all instances
    count = [MMKV restoreAll:nil fromDirectory:dstPath];
    ```

### 自动过期

* v1.3.0 起你可以升级 MMKV 到 key 自动过期特性。注意这是**格式不向下兼容的升级操作**。一旦升级到 key 自动过期，旧版 MMKV (<= v1.2.16) 将无法正常读写该文件。
* **全局过期**. 最简单的用法是给整个文件设定统一的过期间隔。

  ```objective-c
  // expire in a day
  [mmkv enableAutoKeyExpire:MMKVExpireInDay]; // MMKVExpireInDay = 24 * 60 * 60
  ```
  或者，你可以选择只升级 MMKV，但不设置全局过期间隔。这种情况下，默认每个 key 不过期。

  ```objective-c
  // enable auto key expiration without global duration
  [mmkv enableAutoKeyExpire:MMKVExpireNever]; // MMKVExpireNever = 0
  ```
* **单独过期**. 你可以给每个 key 设置单独的过期间隔，区分于文件的全局过期间隔。注意，你仍然需要**先升级 MMKV 为 key 自动过期**。

  ```objective-c
  // enable auto key expiration with an hour duration
  [mmkv enableAutoKeyExpire:MMKVExpireInHour]; // MMKVExpireInHour = 60 * 60

  // set a key with the file's global expiration duration, aka MMKVExpireInHour
  [mmkv setString:@"some value" forKey:@"key_1"];

  // set a special key that expires in two hours
  [mmkv setString:@"some value" forKey:@"key_2" expireDuration:(2 * 60 * 60)];

  // set a special key that never expires
  [mmkv setString:@"some value" forKey:@"key_3" expireDuration:MMKVExpireNever];
  ```
  或者，你可以选择只升级 MMKV，但不设置全局过期间隔。这种情况下，默认每个 key 不过期。

  ```objective-c
  // enable auto key expiration without global duration
  [mmkv enableAutoKeyExpire:MMKVExpireNever]; // MMKVExpireNever = 0

  // set a key that never expires
  [mmkv setString:@"some value" forKey:@"key_1"];

  // set a special key that expires in an hour
  [mmkv setString:@"some value" forKey:@"key_2" expireDuration:MMKVExpireInHour];
  ```
* 过期间隔的**单位是秒**。MMKV 预定义了一些常用间隔，方便大家使用。你也可以使用任意自定义间隔，例如一周是 `7 * 24 * 60 * 60`。
  
  ```objective-c
  typedef NS_ENUM(UInt32, MMKVExpireDuration) {
      MMKVExpireNever = 0,
      MMKVExpireInMinute = 60,
      MMKVExpireInHour = 60 * 60,
      MMKVExpireInDay = 24 * 60 * 60,
      MMKVExpireInMonth = 30 * 24 * 60 * 60,
      MMKVExpireInYear = 365 * 30 * 24 * 60 * 60,
  };
  ```
* 你可以关闭自动过期：

  ```objective-c
  [mmkv disableAutoKeyExpire];
  ```
  **注意：** 关闭后文件格式仍保持升级状态，旧版 MMKV (<= v1.2.16) 仍然无法正常读写。

* 你可以查询未过期的 key：

  ```objective-c
  size_t nonExpiredCount = [mmkv countNonExpiredKeys];
  NSArray *nonExpiredKeys = [mmkv allNonExpiredKeys];
  ```

### 实例工具
* MMKV 提供了多个实用方法用于查询和管理实例：

    ```objective-c
    MMKV *mmkv = [MMKV defaultMMKV];

    // 大小信息
    size_t totalSize = mmkv.totalSize;
    size_t actualSize = mmkv.actualSize;
    size_t keyCount = mmkv.count;

    // 从另一个实例导入
    auto other = [MMKV mmkvWithID:@"other"];
    [mmkv importFrom:other];

    // 手动同步到文件
    [mmkv sync];
    [mmkv async];

    // 大量删除后回收磁盘空间
    [mmkv trim];

    // 清除所有数据但保留文件空间（以便重用）
    [mmkv clearAllWithKeepingSpace];
    ```

### 文件管理
* 你可以检查、验证和删除 MMKV 存储文件：

    ```objective-c
    // 检查 MMKV 文件是否存在
    BOOL exists = [MMKV checkExist:@"MyID"];
    BOOL existsInPath = [MMKV checkExist:@"MyID" rootPath:customPath];

    // 验证文件完整性
    BOOL valid = [MMKV isFileValid:@"MyID"];
    BOOL validInPath = [MMKV isFileValid:@"MyID" rootPath:customPath];

    // 删除 MMKV 存储文件
    [MMKV removeStorage:@"MyID" rootPath:nil];
    ```

### 只读模式
* 自 v2.4.0 起，你可以以**只读模式**打开 MMKV 实例。任何写入操作将被静默忽略。

    ```objective-c
    MMKV *mmkv = [MMKV mmkvWithID:@"MyID" mode:MMKVReadOnly];
    // 或结合多进程模式
    MMKV *mmkv = [MMKV mmkvWithID:@"MyID" mode:MMKVMultiProcess | MMKVReadOnly];
    ```

### 写入前比较
* 自 v2.4.0 起，你可以开启 `enableCompareBeforeSet` 来减少不必要的写入操作。开启后，MMKV 会在写入前比较新旧值，如果相同则跳过写入。

    ```objective-c
    [mmkv enableCompareBeforeSet];
    ```
  **注意：** `enableCompareBeforeSet` 与加密或自动过期**不兼容**。不要在同一个 MMKV 实例上同时开启。

* 你可以稍后关闭它：

    ```objective-c
    [mmkv disableCompareBeforeSet];
    ```

### MMKVConfig
* 自 v2.4.0 起，MMKV 提供了一体化的 C 结构体 `MMKVConfig`，方便创建 MMKV 实例。使用 `MMKVConfigDefault()` 创建带有合理默认值的配置，然后按需修改字段。

    ```objective-c
    MMKVConfig config = MMKVConfigDefault();
    config.cryptKey = [@"My-Encrypt-Key" dataUsingEncoding:NSUTF8StringEncoding];
    config.mode = MMKVMultiProcess;
    auto mmkv = [MMKV mmkvWithID:@"MyID" config:config];

    // 或使用默认 MMKV 配置
    MMKVConfig defaultConfig = MMKVConfigDefault();
    auto defaultKV = [MMKV defaultMMKVWithConfig:defaultConfig];
    ```

  可用字段（均有合理默认值）：

  | 字段 | 类型 | 默认值 | 说明 |
  |---|---|---|---|
  | `mode` | `MMKVMode` | `MMKVSingleProcess` | 单进程或多进程模式 |
  | `cryptKey` | `NSData *` | `nil` | 加密密钥 |
  | `aes256` | `BOOL` | `NO` | 使用 AES-256 密钥长度 |
  | `rootPath` | `NSString *` | `nil` | 自定义根目录 |
  | `expectedCapacity` | `size_t` | `0` | 初始文件大小提示 |
  | `enableKeyExpire` | `NSNumber *` | `nil` | `@YES`/`@NO` 开启/关闭自动过期 |
  | `expiredInSeconds` | `uint32_t` | `0` | 默认过期间隔（秒） |
  | `enableCompareBeforeSet` | `BOOL` | `NO` | 写入前比较值 |
  | `recover` | `MMKVRecoverStrategic` | `MMKVOnErrorNotSet` | 实例级数据恢复策略 |
  | `itemSizeLimit` | `uint32_t` | `0` | 单个 key-value 最大大小（0 = 不限） |

## NameSpace
自 v2.1.0 版本起，MMKV 支持命名空间（NameSpace）功能。该功能主要解决以下问题：

1. **无需初始化即可在其他模块/第三方库/SDK中使用**  
   之前 MMKV 要求使用前必须初始化，在多库场景中难以确保初始化状态及根目录配置。通过命名空间功能，第三方库可直接使用 MMKV 而无需初始化，也无需配置全局根目录。

2. **简化 MMKV 实例组的根目录定制**  
   通过命名空间可轻松管理一组 MMKV 实例的存储路径。

```objective-c
  NSArray *paths = NSSearchPathForDirectoriesInDomains(NSLibraryDirectory, NSUserDomainMask, YES);
  auto libraryPath = (NSString *) [paths firstObject];
  auto rootDir = [libraryPath stringByAppendingPathComponent:@"mmkv_namespace"];

  MMKVNameSpace *ns = [MMKV nameSpace:rootDir];
  MMKV *kv = [ns mmkvWithID:@"test_namespace"];

  // 获取默认命名空间（全局根目录）
  MMKVNameSpace *defaultNS = [MMKV defaultNameSpace];
```

* **在命名空间内备份和恢复：**

  ```objective-c
  // 在命名空间内备份/恢复
  [ns backupOneMMKV:@"test_namespace" toDirectory:dstPath];
  [ns restoreOneMMKV:@"test_namespace" fromDirectory:dstPath];
  [ns backupAllToDirectory:dstPath];
  [ns restoreAllFromDirectory:dstPath];
  ```

* **命名空间实用方法：**

  ```objective-c
  BOOL valid = [ns isFileValid:@"test_namespace"];
  BOOL exists = [ns checkExist:@"test_namespace"];
  [ns removeStorage:@"test_namespace"];
  ```

## Using in C++ code

自 v2.1.0 版本起, 可在 C++ 代码中访问 MMKV 接口.   
适配步骤如下：

1. **引入 MMKV 头文件**  

   ```c++
   #include <MMKVCore/MMKV.h>
   auto ns = MMKV::nameSpace(nameSpaceDir);
   auto kv = ns.mmkvWithID("test_NAPI");
   ```
**注意**  
跟其他平台不一样, 在 iOS/macOS 平台 core lib 的名字是 **MMKVCore** 而不是 **MMKV**, 这是为了避免跟 MMKV 原有的 ObjC 适配层 framework 命名冲突.


## 下一步
* [MMKV 原理](design)
* [iOS 性能对比](iOS_benchmark_cn)
