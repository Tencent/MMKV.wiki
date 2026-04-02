# MMKV for Android
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今在微信上使用，其性能和稳定性经过了时间的验证。近期也已移植到 Android / macOS / Windows / POSIX / HarmonyOS NEXT 平台，一并开源。

## 性能对比
我们将 MMKV 和 SharedPreferences、SQLite 进行对比, 重复读写操作 1k 次。相关测试代码在 `Android/MMKV/mmkvdemo/`。结果如下图表。

* **单进程性能**  
  可见，MMKV 在**写入性能**上远远超越 SharedPreferences & SQLite，在读取性能上也有相近或超越的表现。  
  
  ![](assets/profile_android.png)  
  
  （测试机器是 华为 Mate 20 Pro 128G，Android 10，每组操作重复 1k 次，时间单位是 ms。）

* **多进程性能**  
  可见，MMKV 无论是在**写入性能**还是在**读取性能**，都远远超越 MultiProcessSharedPreferences & SQLite & SQLite， MMKV 在 Android 多进程 key-value 存储组件上是**不二之选**。  

  ![](assets/profile_multiprocess.png)  

  （测试机器是 华为 Mate 20 Pro 128G，Android 10，每组操作重复 1k 次，时间单位是 ms。）
  
## 下一步
* [MMKV 原理](design)
* [Android 多进程设计与实现](android_ipc)
