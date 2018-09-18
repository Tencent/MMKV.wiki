# MMKV for iOS
MMKV is an **efficient**, **samll**, **easy-to-use** mobile key-value storage framework used in the WeChat application. It's currently available on iOS and Android.

## Performance
We test MMKV side-by-side with NSUserDefaults, repeating each operation 1w times. The result is in the chart below. The benchmark code can be found in `iOS/MMKVDemo/MMKVDemo/` project.  

As we can see, MMKV beats NSUserDefaults on **writing** values, while equals or outranges NSUserDefaults on reading values.  

 ![](http://imgcache.oa.com/photos/31601/o_50039ad6ca11f1599c84ac529ff4530a.jpg)
 
 Running on iPhone X 256G, iOS 12 beta 2. Repeating each operation 1w times. Counting in milliseconds.