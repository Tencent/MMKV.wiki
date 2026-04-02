# MMKV for POSIX
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Windows / POSIX / HarmonyOS NEXT 平台，一并开源。

## 使用指南
MMKV 的使用非常简单，所有变更立马生效，无需调用 `save`、`sync`。

### 配置 MMKV 根目录
* 在 App 启动时初始化 MMKV，设定 MMKV 的根目录，例如在 `main()` 函数里：

  ```c++
  #include “MMKV.h”

  int main() {
      std::string rootDir = getYourAppDocumentDir();
      MMKV::initializeMMKV(rootDir);
      //...
  }
  ```

### CRUD 操作
* MMKV 提供一个**全局的实例**，可以直接使用：

   ```c++
  auto mmkv = MMKV::defaultMMKV();

  mmkv->set(true, "bool");
  std::cout << "bool = " << mmkv->getBool("bool") << std::endl;

  mmkv->set(1024, "int32");
  std::cout << "int32 = " << mmkv->getInt32("int32") << std::endl;

  mmkv->set(numeric_limits<uint32_t>::max(), "uint32");
  std::cout << "uint32 = " << mmkv->getUInt32("uint32") << std::endl;

  mmkv->set(numeric_limits<int64_t>::min(), "int64");
  std::cout << "int64 = " << mmkv->getInt64("int64") << std::endl;

  mmkv->set(numeric_limits<uint64_t>::max(), "uint64");
  std::cout << "uint64 = " << mmkv->getUInt64("uint64") << std::endl;

  mmkv->set(3.14f, "float");
  std::cout << "float = " << mmkv->getFloat("float") << std::endl;

  mmkv->set(numeric_limits<double>::max(), "double");
  std::cout << "double = " << mmkv->getDouble("double") << std::endl;

  mmkv->set("Hello, MMKV for Windows", "string");
  std::string result;
  if (mmkv->getString("string", result)) {
      std::cout << "string = " << result << std::endl;
  }
  ```

  可以看到，MMKV 在使用上还是比较简单的。

* **删除 & 查询**：

  ```c++
  auto kv = MMKV::defaultMMKV();
       
  mmkv->removeValueForKey("bool");
  std::cout << "bool = " << mmkv->getBool("bool") << std::endl;

  mmkv->removeValuesForKeys({"int32", "int64"});
  std::cout << "allKeys: ";
  for (auto &key : mmkv->allKeys()) {
      std::cout << key << ", ";
  }
  std::cout << std::endl;
        
  bool hasBool = mmkv->containsKey("bool");
  ```

* 如果不同业务需要**区别存储**，也可以单独创建自己的实例：

  ```c++
  auto mmkv = MMKV::mmkvWithID("MyID");
  mmkv->set(true, "bool");
  ```

* 如果业务需要**多进程访问**，那么在初始化的时候加上标志位 `MMKV.MULTI_PROCESS_MODE`：

  ```c++
  auto mmkv = MMKV::mmkvWithID("InterProcessKV", MMKV_MULTI_PROCESS);
  mmkv->set(true, "bool");
  ```

### 支持的数据类型
* 支持以下 C/C++ 语言基础类型：
  - `bool、int32、int64、uint32、uint64、float、double`

* 支持以下类和容器：
  - `std::string、std::vector<std::string>、mmkv::MMBuffer`

### 日志
* MMKV 默认将日志打印到 stdout，不便于对线上问题进行定位和解决。你可以在 App 启动时接收转发 MMKV 的日志。实现`mmkv::LogHandler()`类型的回调函数，添加类似下面的代码：

    ```c++
    void MyLogHandler(MMKVLogLevel level, const char *file, int line, const char *function, const string &message) {
        auto desc = [level] {
            switch (level) {
                case MMKVLogDebug:
                    return "D";
                case MMKVLogInfo:
                    return "I";
                case MMKVLogWarning:
                    return "W";
                case MMKVLogError:
                    return "E";
                default:
                    return "N";
            }
        }();
        printf("[%s] <%s:%d::%s> %s\n", desc, file, line, function, message.c_str());
    }
    int main() {
        std::string rootDir = getYourAppDocumentDir();
        MMKV::initializeMMKV(rootDir, MMKVLogInfo, MyLogHandler);
        //...
    }
    ```
  至于使用哪个日志组件，我们推荐使用 [xlog](https://github.com/Tencent/mars#mars-xlog-1)，同样也是开源自微信团队。

* 如果你不希望 MMKV 打印日志，你可以一劳永逸地关掉它（虽然我们强烈不建议你这么做）。  
  **注意：**除非有**非常强烈的证据**表明MMKV的日志拖慢了App的速度，你不应该关掉日志。没有日志，日后万一用户有问题，将无法跟进。 

    ```c++
    int main() {
        std::string rootDir = getYourAppDocumentDir();
        MMKV::initializeMMKV(rootDir, MMKVLogNone);
        //...
    }
    ```

### 加密
* MMKV 默认明文存储所有 key-value。如果你担心信息泄露，你可以选择加密 MMKV。MMKV 支持 **AES CFB-128** 和 **AES CFB-256** 两种加密方式。密钥长度决定算法：16 字节以内使用 AES-128，更长的密钥（或显式传入 `aes256 = true`）使用 AES-256。

  ```c++
  std::string cryptKey = "My-Encrypt-Key";
  auto mmkv = MMKV::mmkvWithID("MyID", MMKV_SINGLE_PROCESS, &cryptKey);
  ```

* 你可以更改密钥，也可以将一个加密 MMKV 改成明文，或者反过来。

  ```c++
  // 未加密的 MMKV 实例
  auto kv = MMKV::mmkvWithID("testAES_reKey");

  std::string key1 = "Key_seq_1";
  // 从明文改为 AES-128 加密
  kv->reKey(key1);

  std::string key2 = "Key_Seq_Very_Looooooooong";
  // 更改为 AES-256 密钥长度
  kv->reKey(key2, true);

  // 从加密改为明文
  kv->reKey(std::string());
  ```

### 数据恢复
* 在 crc 校验失败，或者文件长度不对的时候，MMKV 默认会丢弃所有数据。你可以通过实现 `mmkv::MMKVHandler` 并注册来处理错误：

  ```c++
  class MyHandler : public mmkv::MMKVHandler {
  public:
      MMKVRecoverStrategic onMMKVCRCCheckFail(const std::string &mmapID) override {
          return OnErrorRecover;
      }

      MMKVRecoverStrategic onMMKVFileLengthError(const std::string &mmapID) override {
          return OnErrorRecover;
      }
  };

  // 在启动时注册
  MyHandler handler;
  MMKV::registerHandler(&handler);
  ```

  你也可以在初始化时传入 handler：

  ```c++
  MMKV::initializeMMKV(rootDir, MMKVLogInfo, &handler);
  ```

### 内容变更通知
* 你可以在内容被其他进程修改时收到通知：

  ```c++
  class MyHandler : public mmkv::MMKVHandler {
  public:
      void onContentChangedByOuterProcess(const std::string &mmapID) override {
          // 处理内容变更
      }

      void onMMKVContentLoadSuccessfully(const std::string &mmapID) override {
          // 内容加载完成
      }
  };
  ```

### 备份 & 恢复

* MMKV 提供了备份和恢复接口，可用于备份数据到其他目录，并稍后恢复原有数据。

    ```c++
    std::string rootDir = "/tmp/mmkv_backup";
    auto ret = MMKV::backupOneToDirectory(mmapID, rootDir);
    // backup one instance
    var ret = MMKV.backupOneToDirectory(mmapID, backupRootDir);
    // backup all instances
    auto count = MMKV::backupAllToDirectory(rootDir);

    // restore one instance
    ret = MMKV::restoreOneFromDirectory(mmapID, rootDir);
    // restore all instances
    count = MMKV::restoreAllFromDirectory(rootDir);
    ```

### 自动过期

* v1.3.0 起你可以升级 MMKV 到 key 自动过期特性。注意这是**格式不向下兼容的升级操作**。一旦升级到 key 自动过期，旧版 MMKV (<= v1.2.16) 将无法正常读写该文件。
* **全局过期**. 最简单的用法是给整个文件设定统一的过期间隔。

  ```c++
  // expire in a day
  mmkv->enableAutoKeyExpire(24 * 60 * 60);
  ```
  或者，你可以选择只升级 MMKV，但不设置全局过期间隔。这种情况下，默认每个 key 不过期。

  ```c++
  // enable auto key expiration without global duration
  mmkv->enableAutoKeyExpire(MMKV::ExpireNever); // MMKV::ExpireNever = 0
  ```
* **单独过期**. 你可以给每个 key 设置单独的过期间隔，区分于文件的全局过期间隔。注意，你仍然需要**先升级 MMKV 为 key 自动过期**。

  ```c++
  // enable auto key expiration with an hour duration
  mmkv->enableAutoKeyExpire(60 * 60);

  // set a key with the file's global expiration duration, aka 60 * 60
  mmkv->set("some value", "key_1");

  // set a special key that expires in two hours
  mmkv->set("some value", "key_2", 2 * 60 * 60);

  // set a special key that never expires
  mmkv->set("some value", "key_3", MMKV::ExpireNever);
  ```
  或者，你可以选择只升级 MMKV，但不设置全局过期间隔。这种情况下，默认每个 key 不过期。

  ```c++
  // enable auto key expiration without global duration
  mmkv->enableAutoKeyExpire(MMKV::ExpireNever); // MMKV::ExpireNever = 0

  // set a key that never expires
  mmkv->set("some value", "key_1");

  // set a special key that expires in an hour
  mmkv->set("some value", "key_2", 60 * 60);
  ```
* 过期间隔的**单位是秒**。你可以使用任意自定义间隔，例如一周是 `7 * 24 * 60 * 60`。

* 你可以关闭自动过期：

  ```c++
  mmkv->disableAutoKeyExpire();
  ```
  **注意：**关闭后文件格式仍保持升级状态，旧版 MMKV (<= v1.2.16) 仍然无法正常读写。

* 你可以查询未过期的 key：

  ```c++
  auto nonExpiredCount = mmkv->count(true); // true = 过滤过期的
  auto nonExpiredKeys = mmkv->allKeys(true); // true = 过滤过期的
  ```

### 实例工具
* MMKV 提供了多个实用方法用于查询和管理实例：

  ```c++
  auto mmkv = MMKV::defaultMMKV();

  // 大小信息
  auto totalSize = mmkv->totalSize();
  auto actualSize = mmkv->actualSize();
  auto keyCount = mmkv->count();

  // 从另一个实例导入
  auto other = MMKV::mmkvWithID("other");
  mmkv->importFrom(other);

  // 手动同步到文件
  mmkv->sync(MMKV_SYNC);
  mmkv->sync(MMKV_ASYNC);

  // 大量删除后回收磁盘空间
  mmkv->trim();

  // 清除所有数据但保留文件空间（以便重用）
  mmkv->clearAll(true);
  ```

### 文件管理
* 你可以检查、验证和删除 MMKV 存储文件：

  ```c++
  // 检查 MMKV 文件是否存在
  bool exists = MMKV::checkExist("MyID");

  // 验证文件完整性
  bool valid = MMKV::isFileValid("MyID");

  // 删除 MMKV 存储文件
  MMKV::removeStorage("MyID");
  ```

### 只读模式
* 自 v2.4.0 起，你可以以**只读模式**打开 MMKV 实例。任何写入操作将被静默忽略。

  ```c++
  auto mmkv = MMKV::mmkvWithID("MyID", MMKV_READ_ONLY);
  // 或结合多进程模式
  auto mmkv = MMKV::mmkvWithID("MyID", MMKV_MULTI_PROCESS | MMKV_READ_ONLY);
  ```

### 写入前比较
* 自 v2.4.0 起，你可以开启 `enableCompareBeforeSet()` 来减少不必要的写入操作。

  ```c++
  mmkv->enableCompareBeforeSet();
  ```
  **注意：** `enableCompareBeforeSet()` 与加密或自动过期**不兼容**。

* 你可以稍后关闭它：

  ```c++
  mmkv->disableCompareBeforeSet();
  ```

### MMKVConfig
* 自 v2.4.0 起，MMKV 提供了一体化的配置结构 `MMKVConfig`，方便创建 MMKV 实例。它是一个带有默认值的聚合结构——创建后按需设置字段即可。

  ```c++
  MMKVConfig config;
  config.cryptKey = &myKey;  // const std::string*
  config.mode = MMKV_MULTI_PROCESS;
  auto kv = MMKV::mmkvWithID("MyID", config);

  // 或使用默认 MMKV 配置
  MMKVConfig defaultConfig;
  auto defaultKV = MMKV::defaultMMKV(defaultConfig);
  ```

  可用字段（均有合理默认值）：

  | 字段 | 类型 | 默认值 | 说明 |
  |---|---|---|---|
  | `mode` | `MMKVMode` | `MMKV_SINGLE_PROCESS` | 单进程或多进程模式 |
  | `cryptKey` | `const std::string*` | `nullptr` | 加密密钥 |
  | `aes256` | `bool` | `false` | 使用 AES-256 密钥长度 |
  | `rootPath` | `const MMKVPath_t*` | `nullptr` | 自定义根目录 |
  | `expectedCapacity` | `size_t` | `0` | 初始文件大小提示 |
  | `enableKeyExpire` | `std::optional<bool>` | `nullopt` | 开启/关闭自动过期 |
  | `expiredInSeconds` | `uint32_t` | `0` | 默认过期间隔（秒） |
  | `enableCompareBeforeSet` | `bool` | `false` | 写入前比较值 |
  | `recover` | `std::optional<MMKVRecoverStrategic>` | `nullopt` | 实例级数据恢复策略 |
  | `itemSizeLimit` | `uint32_t` | `0` | 单个 key-value 最大大小（0 = 不限） |

## NameSpace
自 v2.1.0 版本起，MMKV 支持命名空间（NameSpace）功能。该功能主要解决以下问题：

1. **无需初始化即可在其他模块/第三方库/SDK中使用**
   之前 MMKV 要求使用前必须初始化，在多库场景中难以确保初始化状态及根目录配置。通过命名空间功能，第三方库可直接使用 MMKV 而无需初始化，也无需配置全局根目录。

2. **简化 MMKV 实例组的根目录定制**
   通过命名空间可轻松管理一组 MMKV 实例的存储路径。

```c++
  std::string rootDir = "/tmp/mmkv_namespace";
  auto ns = MMKV::nameSpace(rootDir);
  auto kv = ns.mmkvWithID(mmapID);
```

* 在命名空间内备份和恢复：

  ```c++
  // 在命名空间内备份/恢复
  ns.backupOneToDirectory(mmapID, dstPath);
  ns.restoreOneFromDirectory(mmapID, dstPath);
  ns.backupAllToDirectory(dstPath);
  ns.restoreAllFromDirectory(dstPath);
  ```

* 命名空间实用方法：

  ```c++
  bool valid = ns.isFileValid(mmapID);
  bool exists = ns.checkExist(mmapID);
  ns.removeStorage(mmapID);
  ```

## 下一步
* [MMKV 原理](design)
* [MMKV for Python](python_setup_cn)
