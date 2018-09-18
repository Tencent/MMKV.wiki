# MMKV for iOS
MMKV 是基于 mmap 内存映射的 key-value 组件，底层序列化/反序列化使用 protobuf 实现，性能高，稳定性强。从 2015 年中至今，在 iOS 微信上使用已有近 3 年，其性能和稳定性经过了时间的验证。近期也已移植到 Android 平台，一并开源.

## iOS 性能对比
我们将 MMKV 和 NSUserDefaults 进行对比，重复读写操作 1w 次。相关测试代码在 `iOS/MMKVDemo/MMKVDemo/`，结果见如下图表。

可见，MMKV 在**写入性能**上远远超越 NSUserDefaults，在读取性能上也有相近或超越的表现。  

![](http://imgcache.oa.com/photos/31601/o_50039ad6ca11f1599c84ac529ff4530a.jpg)

测试机器是 iPhone X 256 G，iOS 12 beta 2，每组操作重复 1w 次，时间单位是 ms。

## 下一步
* [MMKV 原理](design)