# MMKV for Android
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从2015年中至今，在 iOS 微信上使用已有近 3 年，其性能和稳定性经过了时间的验证。

## 性能对比
我们将 MMKV 和 SharedPreferences、SQLite 进行对比, 重复读写操作 1k 次。相关测试代码在 `Android/MMKV/mmkvdemo/`。结果如下图表。

* **单进程性能**  
  可见，MMKV 在**写入性能**上远远超越 SharedPreferences & SQLite，在读取性能上也有相近或超越的表现。  
  
  ![](http://imgcache.oa.com/photos/31601/o_9f1679ab8cabd6aa68ec0f884d672ebf.jpg)  
  
  （测试机器是 Pixel 2 XL 64G，Android 8.1，每组操作重复 1k 次，时间单位是 ms。）

* **多进程性能**  
  可见，MMKV 无论是在**写入性能**还是在**读取性能**，都远远超越 MultiProcessSharedPreferences & SQLite & SQLite， MMKV 在 Android 多进程 key-value 存储组件上是**不二之选**。  

  ![](http://imgcache.oa.com/photos/31601/o_a3ae6dd4fd47d8dcc3fc59df93e5ead7.jpg)  

  （测试机器是 Pixel 2 XL 64G，Android 8.1，每组操作重复 1k 次，时间单位是 ms。）
  
## 下一步
* [MMKV 原理](design)
* [Android 多进程设计与实现](android_ipc)