# MMKV for Android
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Windows / POSIX / HarmonyOS NEXT 平台，一并开源。

## Android 进阶
MMKV 有一些高级设置，可以使得更符合你的需求。

### 日志
* MMKV 默认将日志打印到 logcat，不便于对线上问题进行定位和解决。你可以在 App 启动时接收转发 MMKV 的日志。实现`MMKVHandler`接口，并在初始化时传入 handler：

    ```java
    @Override
    public boolean wantLogRedirecting() {
        return true;
    }

    @Override
    public void mmkvLog(MMKVLogLevel level, String file, int line, String func, String message) {
        String log = "<" + file + ":" + line + "::" + func + "> " + message;
        switch (level) {
            case LevelDebug:
                //Log.d("redirect logging MMKV", log);
                break;
            case LevelInfo:
                //Log.i("redirect logging MMKV", log);
                break;
            case LevelWarning:
                //Log.w("redirect logging MMKV", log);
                break;
            case LevelError:
                //Log.e("redirect logging MMKV", log);
                break;
            case LevelNone:
                //Log.e("redirect logging MMKV", log);
                break;
        }
    }
    ```
  至于使用哪个客户端日志组件，我们推荐使用 [xlog](https://github.com/Tencent/mars#mars-xlog-1)，同样也是开源自微信团队。

* 在初始化时传入 handler：

    ```java
    MMKV.initialize(this, null, null, MMKVLogLevel.LevelInfo, myHandler);
    ```

* 如果你不希望 MMKV 打印日志，你可以关掉它（虽然我们强烈不建议你这么做）。   
  **注意：**除非有**非常强烈的证据**表明MMKV的日志拖慢了App的速度，你不应该关掉日志。没有日志，日后万一用户有问题，将无法跟进。 

    ```java
    MMKV.setLogLevel(MMKVLogLevel.LevelNone);
    ```


### 加密
* MMKV 默认明文存储所有 key-value，依赖 Android 系统的沙盒机制保证文件加密。如果你担心信息泄露，你可以选择加密 MMKV。MMKV 支持 **AES CFB-128** 和 **AES CFB-256** 两种加密方式。密钥长度决定算法：16 字节以内使用 AES-128，更长的密钥（或显式传入 `aes256 = true`）使用 AES-256。MMKV 支持 **AES CFB-128** 和 **AES CFB-256** 两种加密方式。密钥长度决定算法：16 字节以内使用 AES-128，更长的密钥（或显式传入 `aes256 = true`）使用 AES-256。

    ```java
	String cryptKey = "My-Encrypt-Key";
   MMKV kv = MMKV.mmkvWithID("MyID", MMKV.SINGLE_PROCESS_MODE, cryptKey);
    ```

* 你可以更改密钥，也可以将一个加密 MMKV 改成明文，或者反过来。

    ```java
   final String mmapID = "testAES_reKey1";
	// an unencrypted MMKV instance
   MMKV kv = MMKV.mmkvWithID(mmapID, MMKV.SINGLE_PROCESS_MODE, null);
	
	// change from unencrypted to encrypted with AES-128 key length
   kv.reKey("Key_seq_1");

	// change encryption key with AES-256 key length
   kv.reKey("Key_Seq_Very_Looooooooong", true);

	// change from encrypted to unencrypted
	kv.reKey(null);
    ```

### 自定义根目录
* MMKV 默认把文件存放在`$(FilesDir)/mmkv/`目录。你可以在 App 启动时自定义根目录：

    ```java
    String dir = getFilesDir().getAbsolutePath() + "/mmkv_2";
    String rootDir = MMKV.initialize(this, dir);
    Log.i("MMKV", "mmkv root: " + rootDir);
    ```

* MMKV 甚至支持自定义某个文件的目录：

    ```java
    String relativePath = getFilesDir().getAbsolutePath() + "/mmkv_3";
    MMKV kv = MMKV.mmkvWithID("testCustomDir", relativePath);
    ```
  **注意：**官方推荐将 MMKV 文件存储在你 App 的**私有路径内部**，**不要** 存储在 external storage（也就是 SD card）。如果你一定要这样做，你应该遵循 Android 的 [scoped storage](https://developer.android.com/preview/privacy/storage) 指引。

### 自定义 library loader
* 一些 Android 设备（API level 19）在安装/更新 APK 时可能出错, 导致 libmmkv.so 找不到。然后就会遇到 `java.lang.UnsatisfiedLinkError` 之类的 crash。有个开源库 [ReLinker](https://github.com/KeepSafe/ReLinker) 专门解决这个问题，你可以用它来加载 MMKV：

    ```java
    String dir = getFilesDir().getAbsolutePath() + "/mmkv";
    MMKV.initialize(this, dir, new MMKV.LibLoader() {
        @Override
        public void loadLibrary(String libName) {
            ReLinker.loadLibrary(MyApplication.this, libName);
        }
    });
    ```

### Native Buffer
* 当从 MMKV 取一个 `String` or `byte[]`的时候，会有一次从 **native 到 JVM** 的内存拷贝。如果这个值立即传递到另一个 native 库(JNI)，又会有一次从 **JVM 到 native** 的内存拷贝。当这个值比较大的时候，整个过程会非常浪费。Native Buffer 就是为了解决这个问题。  
Native Buffer 是由 native 创建的内存缓冲区，在 Java 里封装成 `NativeBuffer` 类型，可以透明传递到另一个 native 库进行访问处理。整个过程避免了先拷内存到 JVM 又从 JVM 拷回来导致的浪费。示例代码:

    ```java
    int sizeNeeded = kv.getValueActualSize("bytes");
    NativeBuffer nativeBuffer = MMKV.createNativeBuffer(sizeNeeded);
    if (nativeBuffer != null) {
        int size = kv.writeValueToNativeBuffer("bytes", nativeBuffer);
        Log.i("MMKV", "size Needed = " + sizeNeeded + " written size = " + size);

        // pass nativeBuffer to another native library
        // ...

        // destroy when you're done
        MMKV.destroyNativeBuffer(nativeBuffer);
    }
    ```

### 数据恢复
* 在 crc 校验失败，或者文件长度不对的时候，MMKV 默认会丢弃所有数据。你可以让 MMKV 恢复数据。要注意的是修复率无法保证，而且可能修复出奇怪的 key-value。同样地也是实现`MMKVHandler`接口，添加以下代码：

    ```java
    @Override
    public MMKVRecoverStrategic onMMKVCRCCheckFail(String mmapID) {
        return MMKVRecoverStrategic.OnErrorRecover;
    }

    @Override
    public MMKVRecoverStrategic onMMKVFileLengthError(String mmapID) {
        return MMKVRecoverStrategic.OnErrorRecover;
    }
    ```

### 内容变更通知
* 你可以在 MMKV 实例的内容被其他进程修改时收到通知，或在内容加载成功时收到通知。实现以下 `MMKVHandler` 回调：

    ```java
    @Override
    public boolean wantContentChangeNotification() {
        return true;
    }

    @Override
    public void onContentChangedByOuterProcess(String mmapID) {
        Log.i("MMKV", "内容被其他进程修改: " + mmapID);
    }

    @Override
    public void onMMKVContentLoadSuccessfully(String mmapID) {
        Log.i("MMKV", "内容加载成功: " + mmapID);
    }
    ```
  **注意：** `MMKVContentChangeNotification` 已废弃，请使用 `MMKVHandler` 代替。

### 备份 & 恢复

* MMKV 提供了备份和恢复接口，可用于备份数据到其他目录，并稍后恢复原有数据。

    ```java
    String backupRootDir = getFilesDir().getAbsolutePath() + "/mmkv_backup_3";
    // backup one instance
    boolean ret = MMKV.backupOneToDirectory(mmapID, backupRootDir, null);
    // backup all instances
    long count = MMKV.backupAllToDirectory(backupRootDir);

    // restore one instance
    ret = MMKV.restoreOneMMKVFromDirectory(mmapID, backupRootDir, otherDir);
    // restore all instances
    count = MMKV.restoreAllFromDirectory(backupRootDir);
    ```

### 自动过期

* v1.3.0 起你可以升级 MMKV 到 key 自动过期特性。注意这是**格式不向下兼容的升级操作**。一旦升级到 key 自动过期，旧版 MMKV (<= v1.2.16) 将无法正常读写该文件。
* **全局过期**. 最简单的用法是给整个文件设定统一的过期间隔。

  ```java
  // expire in a day
  mmkv.enableAutoKeyExpire(MMKV.ExpireInDay); // MMKV.ExpireInDay = 24 * 60 * 60
  ```
  或者，你可以选择只升级 MMKV，但不设置全局过期间隔。这种情况下，默认每个 key 不过期。

  ```java
  // enable auto key expiration without global duration
  mmkv.enableAutoKeyExpire(MMKV.ExpireNever); // MMKV.ExpireNever = 0
  ```
* **单独过期**. 你可以给每个 key 设置单独的过期间隔，区分于文件的全局过期间隔。注意，你仍然需要**先升级 MMKV 为 key 自动过期**。

  ```java
  // enable auto key expiration with an hour duration
  mmkv.enableAutoKeyExpire(MMKV.ExpireInHour); // MMKV.ExpireInHour = 60 * 60

  // set a key with the file's global expiration duration, aka MMKV.ExpireInHour
  mmkv.encode("key_1", "some value");

  // set a special key that expires in two hours
  mmkv.encode("key_2", "some value", 2 * 60 * 60);

  // set a special key that never expires
  mmkv.encode("key_3", "some value", MMKV.ExpireNever);
  ```
  或者，你可以选择只升级 MMKV，但不设置全局过期间隔。这种情况下，默认每个 key 不过期。

  ```java
  // enable auto key expiration without global duration
  mmkv.enableAutoKeyExpire(MMKV.ExpireNever); // MMKV.ExpireNever = 0

  // set a key that never expires
  mmkv.encode("key_1", "some value");

  // set a special key that expires in an hour
  mmkv.encode("key_2", "some value", MMKV.ExpireInHour);
  ```
* 过期间隔的**单位是秒**。MMKV 预定义了一些常用间隔，方便大家使用。你也可以使用任意自定义间隔，例如一周是 `7 * 24 * 60 * 60`。
  
  ```java
  ExpireNever = 0;
  ExpireInMinute = 60;
  ExpireInHour = 60 * 60;
  ExpireInDay = 24 * 60 * 60;
  ExpireInMonth = 30 * 24 * 60 * 60;
  ExpireInYear = 365 * 30 * 24 * 60 * 60;
  ```

* 你可以关闭自动过期：

  ```java
  mmkv.disableAutoKeyExpire();
  ```
  **注意：** 关闭后文件格式仍保持升级状态，旧版 MMKV (<= v1.2.16) 仍然无法正常读写。

* 你可以查询未过期的 key：

  ```java
  long nonExpiredCount = mmkv.countNonExpiredKeys();
  String[] nonExpiredKeys = mmkv.allNonExpiredKeys();
  ```

### 实例工具
* MMKV 提供了多个实用方法用于查询和管理实例：

    ```java
    MMKV mmkv = MMKV.defaultMMKV();

    // 大小信息
    long totalSize = mmkv.totalSize();
    long actualSize = mmkv.actualSize();
    long keyCount = mmkv.count();

    // 从另一个实例导入
    MMKV other = MMKV.mmkvWithID("other");
    mmkv.importFrom(other);

    // 手动同步到文件
    mmkv.sync();
    mmkv.async();

    // 大量删除后回收磁盘空间
    mmkv.trim();

    // 清除所有数据但保留文件空间（以便重用）
    mmkv.clearAllWithKeepingSpace();
    ```

### 文件管理
* 你可以检查、验证和删除 MMKV 存储文件：

    ```java
    // 检查 MMKV 文件是否存在
    boolean exists = MMKV.checkExist("MyID");

    // 验证文件完整性
    boolean valid = MMKV.isFileValid("MyID");

    // 删除 MMKV 存储文件
    MMKV.removeStorage("MyID");
    ```

### 只读模式
* 自 v2.4.0 起，你可以以**只读模式**打开 MMKV 实例。任何写入操作将被静默忽略。

    ```java
    MMKV mmkv = MMKV.mmkvWithID("MyID", MMKV.READ_ONLY_MODE);
    // 或结合多进程模式
    MMKV mmkv = MMKV.mmkvWithID("MyID", MMKV.MULTI_PROCESS_MODE | MMKV.READ_ONLY_MODE);
    ```

### 写入前比较
* 自 v2.4.0 起，你可以开启 `enableCompareBeforeSet()` 来减少不必要的写入操作。开启后，MMKV 会在写入前比较新旧值，如果相同则跳过写入。

    ```java
    mmkv.enableCompareBeforeSet();
    ```
  **注意：** `enableCompareBeforeSet()` 与加密或自动过期**不兼容**。不要在同一个 MMKV 实例上同时开启。

* 你可以稍后关闭它：

    ```java
    mmkv.disableCompareBeforeSet();
    ```

### MMKVConfig
* 自 v2.4.0 起，MMKV 提供了一体化的配置类 `MMKVConfig`，方便创建 MMKV 实例。它是一个普通的 Java 类，包含公开字段——创建后按需设置即可。

    ```java
    MMKVConfig config = new MMKVConfig();
    config.cryptKey = "My-Encrypt-Key";
    config.mode = MMKV.MULTI_PROCESS_MODE;
    MMKV kv = MMKV.mmkvWithID("MyID", config);

    // 或使用默认 MMKV 配置
    MMKVConfig defaultConfig = new MMKVConfig();
    MMKV defaultKV = MMKV.defaultMMKV(defaultConfig);
    ```

  可用字段（均有合理默认值）：

  | 字段 | 类型 | 默认值 | 说明 |
  |---|---|---|---|
  | `mode` | `int` | `SINGLE_PROCESS_MODE` | 单进程或多进程模式 |
  | `cryptKey` | `String` | `null` | 加密密钥 |
  | `aes256` | `boolean` | `false` | 使用 AES-256 密钥长度 |
  | `rootPath` | `String` | `null` | 自定义根目录 |
  | `expectedCapacity` | `long` | `0` | 初始文件大小提示 |
  | `enableKeyExpire` | `Boolean` | `null` | `true`/`false` 开启/关闭自动过期 |
  | `expiredInSeconds` | `int` | `0` | 默认过期间隔（秒） |
  | `enableCompareBeforeSet` | `boolean` | `false` | 写入前比较值 |
  | `recover` | `MMKVRecoverStrategic` | `null` | 实例级数据恢复策略 |
  | `itemSizeLimit` | `int` | `0` | 单个 key-value 最大大小（0 = 不限） |

## NameSpace
自 v2.1.0 版本起，MMKV 支持命名空间（NameSpace）功能。该功能主要解决以下问题：

1. **无需初始化即可在其他模块/第三方库/SDK中使用**  
   之前 MMKV 要求使用前必须初始化，在多库场景中难以确保初始化状态及根目录配置。通过命名空间功能，第三方库可直接使用 MMKV 而无需初始化，也无需配置全局根目录。

2. **修复自定义根目录下的文件命名错误**  
   历史版本中 Android/OHOS 平台的 MMKV 错误地将 mmapKey 作为 mmapID 使用，这在命名空间功能中会产生问题。自 v2.1.0 起，MMKV 将尝试自动迁移修复此问题。

3. **简化 MMKV 实例组的根目录定制**  
   通过命名空间可轻松管理一组 MMKV 实例的存储路径。

```java
  // 示例代码
  final String nsRoot = getFilesDir().getAbsolutePath() + "/mmkv_namespace";
  final NameSpace ns = MMKV.nameSpace(nsRoot);
  MMKV mmkv = ns.mmkvWithID("test_namespace");

  // 获取默认命名空间（全局根目录）
  NameSpace defaultNS = MMKV.defaultNameSpace();
```

* **在命名空间内备份和恢复：**

  ```java
  // 在命名空间内备份/恢复
  ns.backupOneToDirectory("test_namespace", dstPath);
  ns.restoreOneMMKVFromDirectory("test_namespace", dstPath);
  ```

* **命名空间实用方法：**

  ```java
  boolean valid = ns.isFileValid("test_namespace");
  boolean exists = ns.checkExist("test_namespace");
  ns.removeStorage("test_namespace");
  ```

**重要说明**：  
- 这是**破坏性变更**，建议先升级到**支持自定义目录正向兼容**的 v2.0.2/v1.3.11+ 版本  
- 升级路径：v2.0.2/v1.3.11+ → v2.1.0+（确保平滑过渡）

## 在 C++ 代码中使用  
自 v2.1.0 版本起，可通过 [Prefab](https://developer.android.com/build/native-dependencies) 功能在 C++ 代码中访问 MMKV 接口。  
适配步骤如下：

1. **使用共享链接 libc++ 的 MMKV**  
   若之前使用 `com.tencent.mmkv` 或 `com.tencent.mmkv-static`，需改为 `com.tencent.mmkv-shared`。

2. **在 CMake 项目中链接 MMKV**  

   ```cmake
   # 添加以下两行
   find_package(mmkv REQUIRED CONFIG)
   target_link_libraries(your_awesome_lib mmkv::mmkv)
   ```

3. **引入 MMKV 头文件**  

   ```c++
   #include <MMKV/MMKV.h>
   auto ns = MMKV::nameSpace(nameSpaceDir);  // 创建命名空间
   auto kv = ns.mmkvWithID("test_NDK");      // 获取指定ID的MMKV实例
   ```

**关键说明**：  
- 此功能依赖 Android Gradle Plugin 7.1+ 的 Prefab 支持，推荐升级到 AGP 8+  
- 若遇动态库冲突，可通过 `module...replacedBy...` 强制使用 "com.tencent.mmkv-shared"  
- NDK 最低要求版本为 r21（兼容 C++17 标准）, 可参考 MMKV 所用的 [NDK 版本](https://github.com/Tencent/MMKV/blob/master/Android/MMKV/mmkv/build.gradle#L38)

## 下一步
* [MMKV 原理](design)
* [Android 多进程设计与实现](android_ipc)
* [Android 性能对比](android_benchmark_cn)
