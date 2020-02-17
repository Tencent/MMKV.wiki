# MMKV for iOS/macOS
MMKV is an **efficient**, **small**, **easy-to-use** mobile key-value storage framework used in the WeChat application. It's currently available on both **Android**, **iOS/macOS**, **Win32** and **POSIX**.

## Turtorial
You can use MMKV as you go. All changes are saved immediately, no `synchronize` calls needed. 

### Configuration

* Setup MMKV on App startup, in your `-[MyApp application: didFinishLaunchingWithOptions:]`, add these lines:

    ```objective-c
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        // init MMKV in the main thread
        [MMKV initializeMMKV:nil];

        //...
        return YES;
    }
    ```

### CRUD Operations

* MMKV has a **default instance**, which could be used directly:

    ```objective-c
    MMKV *mmkv = [MMKV defaultMMKV];
    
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
   As you can see，MMKV is quite simple to use.

* If different modules/logics need **isolated storage**, you can also create your own MMKV instance separately:

    ```objective-c
    MMKV *mmkv = [MMKV mmkvWithID:@"MyID"];
    [mmkv setBool:NO forKey:@"bool"];
    ```
* **Deleting, Querying & Enumerating**:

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

### Supported Types
* C/C++ Primitive Types：
  - `bool, int32, int64, uint32, uint64, float, double`
* Objective-C Class：
  - `NSString, NSData, NSDate`
* Any Class that implements `<NSCoding>` protocol.

### Import from NSUserDefaults
* MMKV provides `-[MMKV migrateFromUserDefaults:]`，you can migrate from NSUserDefaults with one line of code.

    ```objective-c
    auto userDefault = [[NSUserDefaults alloc] initWithSuiteName:@"myDefault"];
    auto mmkv = [MMKV mmkvWithID:@"testImportNSUserDefaults"];
    [mmkv migrateFromUserDefaults:userDefault];
    // delete keys & values from userDefault when you're done
    ```

## In Advance
There're some settings on MMKV that tune things to suit your need.  

### Log
* By default, MMKV prints log to console, which is not convenient for diagnosing online issues. You can setup MMKV **log redirecting** on App startup. Implement protocol `MMKVHandler`, add some code like these:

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
  As for a logging tool, we recommand using [xlog](https://github.com/Tencent/mars#xlog-init-1), which also comes from WeChat team.

* You can turn off MMKV's logging once and for all, should you don't want to see those logs (which we strongly disrecommend).  

    ```objective-c
    [MMKV setLogLevel:MMKVLogNone];
    ```

### Recover from data corruption
* By default, MMKV discards all data when there's a crc check fail, or file length is not correct, which might happen on **accidentally shutdown**. You can tell MMKV to recover as much data as possible. The repair rate is not promised, though. And you might get unexpected key-values from recovery. Implement protocol `MMKVHandler`, add some code like these:

    ```objective-c
    - (MMKVRecoverStrategic)onMMKVCRCCheckFail:(NSString *)mmapID {
        return MMKVOnErrorRecover;
    }

    - (MMKVRecoverStrategic)onMMKVFileLengthError:(NSString *)mmapID {
        return MMKVOnErrorRecover;
    }
    ```

### Customize location
* By default, MMKV stores file inside `$(Documents)/mmkv/`. You can customize MMKV's **root directory** on App startup:

    ```objective-c
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSLibraryDirectory, NSUserDomainMask, YES);
    auto libraryPath = (NSString *) [paths firstObject];
    auto rootDir = [libraryPath stringByAppendingPathComponent:@"mmkv_2"];
    [MMKV setMMKVBasePath:rootDir];
    ```

* You can even customize any MMKV instance's location:

    ```objective-c
    auto path = [MMKV mmkvBasePath];
    path = [path stringByDeletingLastPathComponent];
    path = [path stringByAppendingPathComponent:@"mmkv_3"];
    auto mmkv = [MMKV mmkvWithID:@"test/case1" relativePath:path];
    ```

### Encryption
* By default MMKV stores all key-values in plain text on file, relying on iOS's sandbox to make sure the file is encrypted. Should you worry about information leaking, you can choose to encrypt MMKV.

    ```objective-c
	NSData *cryptKey = [@"My-Encrypt-Key" dataUsingEncoding:NSUTF8StringEncoding];
	auto mmkv = [MMKV mmkvWithID:@"MyID" cryptKey:cryptKey];
    ```
* You can change the encryption key later as you like. You can also change an existing MMKV instance from encrypted to unencrypted, or vice versa.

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

## What's Next
* [iOS Performence](iOS_benchmark)
