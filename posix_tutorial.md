# MMKV for POSIX
MMKV is an **efficient**, **small**, **easy-to-use** mobile key-value storage framework used in the WeChat application. It's currently available on **Android**, **iOS/macOS**, **Windows**, **POSIX** and **HarmonyOS NEXT**.

## Tutorial
You can use MMKV as you go. All changes are saved immediately, no `save`, no `sync` calls are needed.  

### Configuration

* Setup MMKV on App startup, say in your `main()`, add these codes:

  ```c++
  #include <MMKV/MMKV.h>

  int main() {
      std::string rootDir = getYourAppDocumentDir();
      MMKV::initializeMMKV(rootDir);
      //...
  }
  ```

### CRUD Operations

* MMKV has a **global instance**, that can be used directly:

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

  As you can see, MMKV is quite easy to use.
    
* **Deleting & Querying**:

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

* If different modules/logics need **isolated storage**, you can also create your own MMKV instance separately:

  ```c++
  auto mmkv = MMKV::mmkvWithID("MyID");
  mmkv->set(true, "bool");
  ```

* If **multi-process accessing** is needed, you can set `MMKV_MULTI_PROCESS` on MMKV initialization:

  ```c++
  auto mmkv = MMKV::mmkvWithID("InterProcessKV", MMKV_MULTI_PROCESS);
  mmkv->set(true, "bool");
  ```

### Supported Types
* Primitive Types:
  - `bool, int32, int64, uint32, uint64, float, double`

* Classes & Collections:
  - `std::string, std::vector<std::string>, mmkv::MMBuffer`

### Logs
* By default, MMKV prints log to `stdout`, which is not convenient for diagnosing online issues. You can set up MMKV **log redirecting** on App startup. Implement callback function with type `mmkv::LogHandler()`, add some code like these:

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
  As for a logging tool, we recommend using [xlog](https://github.com/Tencent/mars#mars-xlog), which also comes from the WeChat team.

* You can turn off MMKV's logging once and for all (which we strongly disrecommend).  
  You should **never turn MMKV's log off** unless you have very strong evidence that it makes your App slow.  

    ```c++
    int main() {
        std::string rootDir = getYourAppDocumentDir();
        MMKV::initializeMMKV(rootDir, MMKVLogNone);
        //...
    }
    ```

### Backup & Restore

* You can use MMKV's backup & restore API to backup your data to somewhere else, and restore them later.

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

### Auto Expiration

* Starting from v1.3.0, you can upgrade MMKV to auto key expiration. Note that this is a **breaking change**. Once upgraded to auto key expiration, the file is not valid for any older version of MMKV (<= v1.2.16) to operate correctly.
* **Global Expiration**. The most simple way to do it is to turn on auto key expiration for all keys in the whole file.

  ```c++
  // expire in a day
  mmkv->enableAutoKeyExpire(24 * 60 * 60);
  ```
  Or, if you prefer, you can enable auto key expiration without setting a global expiration duration. In this case, each key is not expired by default.

  ```c++
  // enable auto key expiration without global duration
  mmkv->enableAutoKeyExpire(MMKV::ExpireNever); // MMKV::ExpireNever = 0
  ```
* **Individual Expiration**. You can set a special expiration duration for a key, regardless with the file has a global duration or not. Note that you have to **enable auto key expiration first**.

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
  Or, if you prefer, you can enable auto key expiration without setting a global expiration duration. In this case, each key is not expired by default.

  ```c++
  // enable auto key expiration without global duration
  mmkv->enableAutoKeyExpire(MMKV::ExpireNever); // MMKV::ExpireNever = 0

  // set a key that never expires
  mmkv->set("some value", "key_1");

  // set a special key that expires in an hour
  mmkv->set("some value", "key_2", 60 * 60);
  ```
* The expire duration is counted **in seconds**. You can use any other duration you prefer. For example, expiration in a week is `7 * 24 * 60 * 60`.

### Compare Before Set
* Starting from v2.4.0, you can turn on `enableCompareBeforeSet()` to reduce unnecessary write operations.

  ```c++
  mmkv->enableCompareBeforeSet();
  ```
  **Note:** `enableCompareBeforeSet()` is **NOT compatible** with encryption or auto key expiration.

### MMKVConfig
* Starting from v2.4.0, MMKV provides an all-in-one config struct `MMKVConfig` for convenient instance creation.

  ```c++
  MMKVConfig config("MyID");
  config.cryptKey = "My-Encrypt-Key";
  config.mode = MMKV_MULTI_PROCESS;
  auto kv = MMKV::mmkvWithID(config);
  ```

## NameSpace
Starting from v2.1.0, MMKV supports the NameSpace feature. It’s primarily designed to solve these problems:
1. **Using in other modules/3rd lib/SDK without initialization**
   Traditionary MMKV requires initialized before use, and it will cause problem in multiple libs for one can’t be sure if MMKV has been initialized, nor can be sure of the root directory of MMKV. With NameSpace, a lib can use MMKV without initialization, and of cause without configuring global root directory.
2. **Make customizing root directory easy**
   Using NameSpace you can customize the root directory of a group of MMKV instances easily.

```c++
  std::string rootDir = "/tmp/mmkv_namespace";
  auto ns = MMKV::nameSpace(rootDir);
  auto kv = ns.mmkvWithID(mmapID);
```

## Next
* [MMKV Design](design_eng)
* [MMKV for Python](python_setup)
