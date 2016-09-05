android是基于java的开发，做java开发相对简单，不像C++要关心内存，各种内存问题搞的焦头烂额。但是否真的就完全不用关心内存问题了呢？不行。**android也有一些内存问题，内存泄露、OOM、内存占用过多，GC回收导致性能下降等。**这里不讲这些具体的问题，主要分析下一个app会用到那些内存，以及这些内存的特点，这些内存在使用上有什么要注意的地方。

### 一、app用到的内存       
查看app运行时的内存占用情况，android开发工具提供了一个命令，这个命令的输出基本描述app所占用内存的信息，不同版本系统的输出略有差异。
```shell
adb shell dumpsys meminfo <package_name|pid> [-d]
//The -d flag prints more info related to Dalvik and ART memory usage.
```

**从内存是否包括共享内存的角度，可分为：**             
Private (Clean and Dirty) RAM       
私有内存，被app单独占用（没有与其他进程共享）的内存。如果app进程退出的话，系统可以回收这么多内存。      
 
Proportional Set Size (PSS)        
按比例分配占用内存，除了Private RAM，PSS还包括与其他进程共享的内存，在计算进程这部分内存大小时，按比例计算。PSS一般是大于Private RAM的。

**从内存是否被修改的角度，可分为：**         
Clean RAM          
内存在分配时，用磁盘的镜像或资源文件，或者是用0，对内存进行了填充，如果这部内存一直没有修改，就是Clean RAM。一般apk、so、tff等程序或资源文件的内存映射区域就是Clean RAM。Clean RAM可在必要时进行回收，没有影响，不会造成数据丢失。      

Dirty RAM     
相关，如果内存的内容有修改过，就是Dirty RAM。 参照linux的说法：Dirty means "might need writing to disk or swap." 就是说这部分内存要么一直占着，如果要回收使用，必须将其内存写到磁盘或交换区，否则就会造成数据丢失。

结合上面的两个角度，就可以有4种内存。私有内存一般是Dirty的，如虚拟机中通过new分配的内存；也有Clean的，如so或dex的内存映射区域。共享内存一般都是clean的，如共享的代码或资源；也有dirty，比较少。如果共享的内存是dirty（有修改）的，这个修改会影响到共享这个内存的所有进程（类似于进程间的全局状态量）。应该还有一种情况：clean的共享内存，如果其中一个进程要修改，这个进程会复制一份出来，成为私有dirty内存，这样修改就不会影响其他共享进程。

清楚了两个角度的内存后，选择一个测试app，我们看下上面命令的输出：
```
//Nexus 5 Android 4.4.4
$ adb shell dumpsys meminfo com.sample
Applications Memory Usage (kB):
Uptime: 9384089 Realtime: 16290323

** MEMINFO in pid 4893 [com.sample] **
                   Pss  Private  Private  Swapped     Heap     Heap     Heap
                 Total    Dirty    Clean    Dirty     Size    Alloc     Free
                ------   ------   ------   ------   ------   ------   ------
  Native Heap     2181     2164        0        0     5616     4895      228
  Dalvik Heap     1664      960        0        0    17228    17130       98
 Dalvik Other     1175     1076        0        0                           
        Stack       76       76        0        0                           
    Other dev     1086     1040        4        0                           
     .so mmap      731      364        0        0                           
    .apk mmap       57        0        0        0                           
    .ttf mmap        2        0        0        0                           
    .dex mmap     1007       68      732        0                           
   Other mmap        5        4        0        0                           
     Graphics    41056    41056        0        0                           
           GL     3344     3344        0        0                           
      Unknown       72       72        0        0                           
        TOTAL    52456    50224      736        0    22844    22025      326
 
 Objects
               Views:       47         ViewRootImpl:        1
         AppContexts:        3           Activities:        1
              Assets:        2        AssetManagers:        2
       Local Binders:        7        Proxy Binders:       15
    Death Recipients:        0
     OpenSSL Sockets:        0
 
 SQL
         MEMORY_USED:        0
  PAGECACHE_OVERFLOW:        0          MALLOC_SIZE:        0

```
Applications Memory Usage (kB)：所有内存大小数值单位是kB。        
Uptime: 9384089 Realtime: 16290323：upTime是系统启动以来的时间，不包括休眠时间；Realtime是也是启动时间，但包括休眠时间。upTime与Realtime单位都是微秒。        

接着就是内存信息的详细展示，是一个二维的表格，纵向是内存是否共享及是否修改的角度，横向就是内存用途的角度。下面从用途的角度说下各个内存空间的使用及实现。
Native内存（Native Heap）        

虚拟机内存（Dalvik Heap）

http://www.programering.com/a/MDNyEzNwATg.html   
http://stackoverflow.com/questions/2298208/how-do-i-discover-memory-usage-of-my-application-in-android     
https://developer.android.com/studio/profile/investigate-ram.html#LogMessages
https://developer.android.com/training/articles/memory.html#Android
