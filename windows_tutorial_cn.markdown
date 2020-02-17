# MMKV for Win32
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Win32 / POSIX 平台，一并开源。

## 使用指南
MMKV 的使用非常简单，所有变更立马生效，无需调用 `save`、`sync`。

### 配置 MMKV 根目录
* 在 App 启动时初始化 MMKV，设定 MMKV 的根目录，例如在 `main()` 函数里：

  ```C++
  #include <MMKV/MMKV.h>

  int main() {
      std::wstring rootDir = getYourAppDocumentDir();
      MMKV::initializeMMKV(rootDir);
      //...
  }
  ```

### CRUD 操作
* MMKV 提供一个**全局的实例**，可以直接使用：

   ```C++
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

  mmkv->set("Hello, MMKV for Win32", "string");
  std::string result;
  if (mmkv->getString("string", result)) {
      std::cout << "string = " << result << std::endl;
  }
  ```

  可以看到，MMKV 在使用上还是比较简单的。

* **删除 & 查询**：

  ```C++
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

  ```C++
  auto mmkv = MMKV::mmkvWithID("MyID");
  mmkv->set(true, "bool");
  ```

* 如果业务需要**多进程访问**，那么在初始化的时候加上标志位 `MMKV.MULTI_PROCESS_MODE`：

  ```C++
  auto mmkv = MMKV::mmkvWithID("InterProcessKV", MMKV_MULTI_PROCESS);
  mmkv->set(true, "bool");
  ```

### 支持的数据类型
* 支持以下 C/C++ 语言基础类型：
  - `bool、int32、int64、uint32、uint64、float、double`

* 支持以下类和容器：
  - `std::string、std::vector<std::string>、mmkv::MMBuffer`

## 下一步
* [MMKV 原理](design)
