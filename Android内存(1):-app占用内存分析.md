android是基于java的开发，做java开发相对简单，不像C++要关心内存，各种内存问题搞的焦头烂额。但是否真的就完全不用关心内存问题了呢？不行。**android也有一些内存问题，内存泄露、OOM、内存占用过多，GC回收导致性能下降等。**这里不讲这些具体的问题，主要分析下一个app会用到那些内存，以及这些内存的特点，这些内存在使用上有什么要注意的地方。

### 一、app用到的内存       
查看app运行时的内存占用情况，android开发工具提供了一个命令，这个命令的输出基本描述app所占用内存的信息，不同版本系统的输出略有差异。
```shell
adb shell dumpsys meminfo <package_name|pid> [-d]
//The -d flag prints more info related to Dalvik and ART memory usage.
```

**从内存是否共享的角度，可分为：**             
Private (Clean and Dirty) RAM       
私有内存，被app单独占用（没有与其他进程共享）的内存。如果app进程退出的话，系统可以回收这么多内存。      
 
Proportional Set Size (PSS)        
按比例分配占用内存，除了Private RAM，PSS还包括与其他进程共享的内存，在计算进程这部分内存大小时，按比例计算。PSS一般是大于Private RAM的。

**从内存是否被修改的角度，可分为：**         
Clean RAM          
内存在分配时，用磁盘的镜像或资源文件，或者是用0，对内存进行了填充，如果这部内存一直没有修改，就是Clean RAM。一般apk、so、tff等程序或资源文件的内存映射区域就是Clean RAM。Clean RAM可在必要时进行回收，没有影响，不会造成数据丢失。      

Dirty RAM     
相关，如果内存的内容有修改过，就是Dirty RAM。 按照LINUX的说法：Dirty means "might need writing to disk or swap.“ 就是说这部分内存要么一直占着，如果在回收使用，必须将其内存写到磁盘或交换区，否则就会造成内容丢失。

### 二、虚拟机内存（Dalvik Heap）

### 三、Native内存

http://www.programering.com/a/MDNyEzNwATg.html   
http://stackoverflow.com/questions/2298208/how-do-i-discover-memory-usage-of-my-application-in-android     
https://developer.android.com/studio/profile/investigate-ram.html#LogMessages
https://developer.android.com/training/articles/memory.html#Android
