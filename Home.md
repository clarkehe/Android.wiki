      
### Binder与Ashm
为什么将Binder与Ashm匿名共享内存放在开头，因为Binder与Ashm是Android在Linux内核上新加的机制，都是IPC机制。Binder是整个Android系统的核心机制，理解Binder对理解整个系统至关重要。对于Binder机制的介绍可以看universus写的《Android Binder设计与实现》。另外还两个老外介绍Binder的PPT也不错。      
     
[Android Binder设计与实现 - 设计篇](http://blog.csdn.net/universus/article/details/6211589)     
[inter-process method invocation in Android ](https://github.com/clarkehe/Binder/blob/master/doc/androidipm20110409-110409000514-phpapp01.pdf) （相对入门一点，可以先看这个）    
[Deep Dive into Android IPC:Binder Framework](https://github.com/clarkehe/Binder/blob/master/doc/Deep%20Dive%20into%20Android%20IPC:Binder%20Framework.pdf)      
[android与linux的关系（看前几页PPT就好了）](https://events.linuxfoundation.org/images/stories/slides/jls09/jls09_torres.pdf)

Android的匿名共享内存机制是在内核实现的，也是基于Linux内核本身的共享内存机制，作了一层封装。Android提供了匿名共享内存的C运行库访问接口（但NDK不能使用），Java层也有访问接口，就是MemoryFile，通过研究MemoryFile可以了解匿名内存的机制。

[ An Introduction to Android Shared Memory](http://notjustburritos.tumblr.com/post/21442138796/an-introduction-to-android-shared-memory)       
[Android Binder 分析——匿名共享内存（Ashmem）](http://light3moon.com/2015/01/28/Android%20Binder%20%E5%88%86%E6%9E%90%E2%80%94%E2%80%94%E5%8C%BF%E5%90%8D%E5%85%B1%E4%BA%AB%E5%86%85%E5%AD%98[Ashmem]/)         
[Android系统匿名共享内存Ashmem（Anonymous Shared Memory）简要介绍和学习计划](http://blog.csdn.net/luoshengyang/article/details/6651971)     

Linux下的IPC机制，有System V and POSIX两个标准，提供的接口会不一样，其中就有共享内存的访问接口（shm_open/shmget），但在NDK下这两套接口都不能用。           

[Linux System V and POSIX IPC Examples](http://www.hildstrom.com/projects/ipc_sysv_posix/index.html)

### 绘制系统
绘制系统，关键就是了解SurfaceFlinger服务进程工作原理，知道有硬件绘制与软件绘制。在应用层，需要知道View、Surface、SurfaceHolder 、SurfaceTexture、SurfaceView、GLSurfaceView、TextureView的用法及区别。结合实际经验及源码，对Surface及SurfaceTexure进行了初始的分析。

[Surface](https://github.com/clarkehe/work/wiki/Android%E7%BB%98%E5%88%B6%E7%B3%BB%E7%BB%9F(1):-Surface)                    
[SurfaceTexture](https://github.com/clarkehe/work/wiki/Android%E7%BB%98%E5%88%B6%E7%B3%BB%E7%BB%9F(3):-SurfaceTexture)       
[Android 5.0(Lollipop)中的SurfaceTexture，TextureView, SurfaceView和GLSurfaceView](http://blog.csdn.net/jinzhuojun/article/details/44062175)     
[Android Graphics](https://source.android.com/devices/graphics/index.html)   

### 网络
[网络(1): 两个概念，延迟与丢包率](https://github.com/clarkehe/work/wiki/%E7%BD%91%E7%BB%9C(1):-%E4%B8%A4%E4%B8%AA%E6%A6%82%E5%BF%B5%EF%BC%8C%E5%BB%B6%E8%BF%9F%E4%B8%8E%E4%B8%A2%E5%8C%85%E7%8E%87)      
[网络(2): 域名劫持](https://github.com/clarkehe/work/wiki/%E7%BD%91%E7%BB%9C(2):-%E5%9F%9F%E5%90%8D%E5%8A%AB%E6%8C%81)

### 内存
[内存(1): app内存浅析](https://github.com/clarkehe/work/wiki/Android%E5%86%85%E5%AD%98(1):-app%E5%86%85%E5%AD%98%E6%B5%85%E6%9E%90)                 
[内存(2): 内存缓存之LruCache](https://github.com/clarkehe/work/wiki/Android%E5%86%85%E5%AD%98(2):-%E5%86%85%E5%AD%98%E7%BC%93%E5%AD%98%E4%B9%8BLruCache)                  
[内存(3): 进程回收机制(low memory killer)](https://github.com/clarkehe/work/wiki/Android%E5%86%85%E5%AD%98(3):-%E8%BF%9B%E7%A8%8B%E5%9B%9E%E6%94%B6%E6%9C%BA%E5%88%B6(low-memory-killer))                                 
[内存(4): GC机制(low memory killer)](https://github.com/clarkehe/work/wiki/Android%E5%86%85%E5%AD%98(4):-GC%E6%9C%BA%E5%88%B6)                                    
[内存(5): 内存分析工具](https://github.com/clarkehe/work/wiki/Android%E5%86%85%E5%AD%98(5):-%E5%86%85%E5%AD%98%E5%88%86%E6%9E%90%E5%B7%A5%E5%85%B7)                                    

### 省电
[手机休眠引发的“血案”](https://github.com/clarkehe/work/wiki/%E6%89%8B%E6%9C%BA%E4%BC%91%E7%9C%A0%E5%BC%95%E5%8F%91%E7%9A%84%E2%80%9C%E8%A1%80%E6%A1%88%E2%80%9D)                   
[Android休眠机制](https://github.com/clarkehe/work/wiki/Android%E4%BC%91%E7%9C%A0%E6%9C%BA%E5%88%B6)                 
[耗电分析](https://github.com/clarkehe/work/wiki/Android%E4%BC%91%E7%9C%A0%E6%9C%BA%E5%88%B6)           

### 性能优化
[性能(1): 使用SysTrace定位及优化性能问题实战](https://github.com/clarkehe/work/wiki/Android%E6%80%A7%E8%83%BD(1):-%E4%BD%BF%E7%94%A8SysTrace%E5%AE%9A%E4%BD%8D%E5%8F%8A%E4%BC%98%E5%8C%96%E6%80%A7%E8%83%BD%E9%97%AE%E9%A2%98%E5%AE%9E%E6%88%98)        
[性能(2): TraceView](https://github.com/clarkehe/work/wiki/Android%E6%80%A7%E8%83%BD(2):-TraceView)

### 热补丁与插件化
2016年，热补丁技术很火，TX就出了三个方案，阿里出了两个方案，以WX出的Tinker方案最有代表性，Tinker已经开源。
理解插件机制，要理解Android下Dex文件及Class的加载机制，虚拟机不同实现对补丁方案也有影响。

插件化技术的比较早一点，开源的方案也比较多。插件用的技术与热补丁有一些相似之处，不同的要处理四大组件的生命周期。

[补丁方案及原理](https://github.com/clarkehe/work/wiki/%E7%83%AD%E8%A1%A5%E4%B8%81(1):-%E8%A1%A5%E4%B8%81%E6%96%B9%E6%A1%88%E5%8F%8A%E5%8E%9F%E7%90%86)           

### 包大小

### H5

###架构
       
###音视频与直播技术
2016年直播应用大爆发，说下与直播相关的技术问题。建议先看下《移动直播技术秒开优化经验（含PPT）》，对视频直播的整个技术栈及相关问题有比较清晰的描述。

[移动直播技术秒开优化经验（含PPT）](http://weibo.com/ttarticle/p/show?id=2309403969318634263193)              
[H264编码模式](https://github.com/clarkehe/work/wiki/%E8%A7%86%E9%A2%91(1):-H264%E7%BC%96%E7%A0%81%E6%A8%A1%E5%BC%8F)              
[视频直播协议](https://github.com/clarkehe/work/wiki/%E8%A7%86%E9%A2%91%E7%9B%B4%E6%92%AD%E5%8D%8F%E8%AE%AE)

### 测试

### Coding技术
[Coding(1): 侵入式接口、反向控制、依赖注入](https://github.com/clarkehe/work/wiki/Coding(1):-%E4%BE%B5%E5%85%A5%E5%BC%8F%E6%8E%A5%E5%8F%A3%E3%80%81%E5%8F%8D%E5%90%91%E6%8E%A7%E5%88%B6%E3%80%81%E4%BE%9D%E8%B5%96%E6%B3%A8%E5%85%A5)              
[Coding(2): 函数式编程、响应函数式编程](https://github.com/clarkehe/work/wiki/Coding(2):-%E5%87%BD%E6%95%B0%E5%BC%8F%E7%BC%96%E7%A8%8B%E3%80%81%E5%93%8D%E5%BA%94%E5%87%BD%E6%95%B0%E5%BC%8F%E7%BC%96%E7%A8%8B)             
[Coding(3): 闭包、Lambda表达式](https://github.com/clarkehe/work/wiki/Coding(3):-%E9%97%AD%E5%8C%85%E3%80%81Lambda%E8%A1%A8%E8%BE%BE%E5%BC%8F)                          
[Coding(4): RxJava](https://github.com/clarkehe/work/wiki/Coding(4):-RxJava)               
[Coding(6): 注解及ButterKnife](https://github.com/clarkehe/work/wiki/Coding(6):-%E6%B3%A8%E8%A7%A3%E5%8F%8AButterKnife)        
[Coding(7): Glide使用及注意的地方](https://github.com/clarkehe/work/wiki/Coding(7):-Glide%E4%BD%BF%E7%94%A8%E5%8F%8A%E6%B3%A8%E6%84%8F%E7%9A%84%E5%9C%B0%E6%96%B9)             

### Android相关
[Android(1): Activity生命周期中的onSaveInstanceState](https://github.com/clarkehe/work/wiki/Android(1):-Activity%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E4%B8%AD%E7%9A%84onSaveInstanceState)          
[Android(2): 事件分发机制](https://github.com/clarkehe/work/wiki/Android(2):-%E4%BA%8B%E4%BB%B6%E5%88%86%E5%8F%91%E6%9C%BA%E5%88%B6)        
[Android(3): Service Intent must be explicit 异常解决](https://github.com/clarkehe/work/wiki/Android(3):-Service-Intent-must-be-explicit-%E5%BC%82%E5%B8%B8%E8%A7%A3%E5%86%B3)           
[Android(4): ClassLoader与MultiDex分包](https://github.com/clarkehe/work/wiki/Android(4):-ClassLoader%E4%B8%8EMultiDex%E5%88%86%E5%8C%85)         
[Android(5): Set service foreground with notification](https://github.com/clarkehe/work/wiki/Android(5):-Set-service-foreground-with-notification)             
[Android(6): Get running app for Android 5.1](https://github.com/clarkehe/work/wiki/Android(6):-Get-running-app-for-Android-5.1)        
[Android(7): Crash及ANR捕捉上报](https://github.com/clarkehe/work/wiki/Android(7):-Crash%E5%8F%8AANR%E6%8D%95%E6%8D%89%E4%B8%8A%E6%8A%A5)         
[Android(8): 代码质量检查](https://github.com/clarkehe/work/wiki/Android(8):-%E4%BB%A3%E7%A0%81%E8%B4%A8%E9%87%8F%E6%A3%80%E6%9F%A5)       
[Android(9): 国产机的那些坑](https://github.com/clarkehe/work/wiki/Android(9):-%E5%9B%BD%E4%BA%A7%E6%9C%BA%E7%9A%84%E9%82%A3%E4%BA%9B%E5%9D%91)           
[Android(10): 进程保活实战](https://github.com/clarkehe/work/wiki/Android(10):-%E8%BF%9B%E7%A8%8B%E4%BF%9D%E6%B4%BB%E5%AE%9E%E6%88%98)              
[Android(11): 代码混淆](https://github.com/clarkehe/work/wiki/Android(11):-%E4%BB%A3%E7%A0%81%E6%B7%B7%E6%B7%86)            
[Android(12): APK签名](https://github.com/clarkehe/work/wiki/Android(12):-APK%E7%AD%BE%E5%90%8D)           
[Android(14): Dialog、AlertDialog、PopupWindow、DialogFragment](https://github.com/clarkehe/work/wiki/Android(14):-Dialog%E3%80%81AlertDialog%E3%80%81PopupWindow%E3%80%81DialogFragment)                 
[Android(15): Handling Runtime Changes（屏幕方向发生变化）](https://github.com/clarkehe/work/wiki/Android(15):-Handling-Runtime-Changes%EF%BC%88%E5%B1%8F%E5%B9%95%E6%96%B9%E5%90%91%E5%8F%91%E7%94%9F%E5%8F%98%E5%8C%96%EF%BC%89)             
[Android(16): AsyncTask、Thread区别](https://github.com/clarkehe/work/wiki/Android(16):-AsyncTask%E3%80%81Thread%E5%8C%BA%E5%88%AB)             
[android(17): View三大属性参数：attrs、defStyleAttr、defStyleRes](https://github.com/clarkehe/work/wiki/android(17):-View%E4%B8%89%E5%A4%A7%E5%B1%9E%E6%80%A7%E5%8F%82%E6%95%B0%EF%BC%9Aattrs%E3%80%81defStyleAttr%E3%80%81defStyleRes)              
[android(18): Fragment常见的坑](https://github.com/clarkehe/work/wiki/android(18):-Fragment%E5%B8%B8%E8%A7%81%E7%9A%84%E5%9D%91)      
[Android(19): ViewController的设计](https://github.com/clarkehe/work/wiki/Android(19):-ViewController%E7%9A%84%E8%AE%BE%E8%AE%A1)                 
[Android(20): 下拉刷新的实现](https://github.com/clarkehe/work/wiki/Android(20):-%E4%B8%8B%E6%8B%89%E5%88%B7%E6%96%B0%E7%9A%84%E5%AE%9E%E7%8E%B0) 

### 杂谈
[从PC角度看移动端开发技术](https://github.com/clarkehe/work/wiki/Android(13):-%E4%BB%8EPC%E7%AB%AF%E5%BC%80%E5%8F%91%E8%A7%92%E5%BA%A6%E7%9C%8B%E7%A7%BB%E5%8A%A8%E7%AB%AF%E5%BC%80%E5%8F%91)     
[抽象思维](https://github.com/clarkehe/work/wiki/Coding(5):-%E6%8A%BD%E8%B1%A1%E6%80%9D%E7%BB%B4)            
[杂谈(1): 技术方案的选择也要考虑用户的价值与利益](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(1):-%E6%8A%80%E6%9C%AF%E6%96%B9%E6%A1%88%E7%9A%84%E9%80%89%E6%8B%A9%E4%B9%9F%E8%A6%81%E8%80%83%E8%99%91%E7%94%A8%E6%88%B7%E7%9A%84%E4%BB%B7%E5%80%BC%E4%B8%8E%E5%88%A9%E7%9B%8A)               
[杂谈(2): 沟通与团队合作](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(2):-%E6%B2%9F%E9%80%9A%E4%B8%8E%E5%9B%A2%E9%98%9F%E5%90%88%E4%BD%9C)        
[杂谈(3): 自省沟通](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(3):-%E8%87%AA%E7%9C%81%E6%B2%9F%E9%80%9A)          
[杂谈(4): 这个Bug改不改？](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(4):-%E8%BF%99%E4%B8%AABug%E6%94%B9%E4%B8%8D%E6%94%B9%EF%BC%9F)             
[杂谈(5): 工作沟通要带有目的](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(5):-%E5%B7%A5%E4%BD%9C%E6%B2%9F%E9%80%9A%E8%A6%81%E5%B8%A6%E6%9C%89%E7%9B%AE%E7%9A%84)        
[杂谈(6): 目标沟通，SMART原则](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(6):-%E7%9B%AE%E6%A0%87%E6%B2%9F%E9%80%9A%EF%BC%8CSMART%E5%8E%9F%E5%88%99)           
[杂谈(7): 《情商》读后感之一](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(7):-%E3%80%8A%E6%83%85%E5%95%86%E3%80%8B%E8%AF%BB%E5%90%8E%E6%84%9F%E4%B9%8B%E4%B8%80)                     
[杂谈(8): 修心，让自己安静下来](https://github.com/clarkehe/work/wiki/%E6%9D%82%E8%B0%88(8):-%E4%BF%AE%E5%BF%83%EF%BC%8C%E8%AE%A9%E8%87%AA%E5%B7%B1%E5%AE%89%E9%9D%99%E4%B8%8B%E6%9D%A5)

### 面试
[面试(1): 知乎上的经验（汤涛）](https://github.com/clarkehe/work/wiki/%E9%9D%A2%E8%AF%95(1):-%E7%9F%A5%E4%B9%8E%E4%B8%8A%E7%9A%84%E7%BB%8F%E9%AA%8C%EF%BC%88%E6%B1%A4%E6%B6%9B%EF%BC%89)          
[面试(2): 最近面试总结](https://github.com/clarkehe/work/wiki/%E9%9D%A2%E8%AF%95(2):-%E6%9C%80%E8%BF%91%E9%9D%A2%E8%AF%95%E6%80%BB%E7%BB%93)      

### 项目团队
[项目经验(1): 手游宝一年的总结](https://github.com/clarkehe/work/wiki/%E9%A1%B9%E7%9B%AE%E7%BB%8F%E9%AA%8C(1):-%E6%89%8B%E6%B8%B8%E5%AE%9D%E4%B8%80%E5%B9%B4%E7%9A%84%E6%80%BB%E7%BB%93)           
[项目经验(2): 评价与考核](https://github.com/clarkehe/work/wiki/%E9%A1%B9%E7%9B%AE%E7%BB%8F%E9%AA%8C(2):-%E8%AF%84%E4%BB%B7%E4%B8%8E%E8%80%83%E6%A0%B8)            
项目经验3：[技术Leader的职责](https://github.com/clarkehe/work/wiki/%E6%8A%80%E6%9C%AFLeader%E7%9A%84%E8%81%8C%E8%B4%A3)

### 产品
产品1：[我对产品的看法](https://github.com/clarkehe/work/wiki/%E6%88%91%E5%AF%B9%E4%BA%A7%E5%93%81%E7%9A%84%E7%9C%8B%E6%B3%95)       
产品2：[《取舍与敏捷》](https://github.com/clarkehe/work/wiki/%E3%80%8A%E5%8F%96%E8%88%8D%E4%B8%8E%E6%95%8F%E6%8D%B7%E3%80%8B)      
产品（转1）[Pony对QQMail的邮件摘录](http://wenku.baidu.com/view/d7f60a8471fe910ef12df8a0.html)            
产品（转2）[马化腾培训教材：让产品自己召人](http://wenku.baidu.com/view/5c53dd27ccbff121dd3683fd.html)          
产品（转3）[产品设计与用户体验--马化腾](http://wenku.baidu.com/view/a226ad6483d049649a66581d.html)          

### 其他
[转载1: 我在Facebook的十点经验分享](https://github.com/clarkehe/work/wiki/%E8%BD%AC%E8%BD%BD1:-%E6%88%91%E5%9C%A8Facebook%E7%9A%84%E5%8D%81%E7%82%B9%E7%BB%8F%E9%AA%8C%E5%88%86%E4%BA%AB)   
Mac开发环境工具配置