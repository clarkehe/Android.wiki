android是基于java的开发，做java开发相对简单，不像C++要关心内存，各种内存问题搞的焦头烂额。但是否真的就完全不用关心内存问题了呢？不行。**android也有一些内存问题，内存泄露、OOM、内存占用过多，GC回收导致性能下降等。**这里不讲这些具体的问题，主要分析下一个app会用到那些内存，以及这些内存的特点，这些内存在使用上有什么要注意的地方。

### 一、app用到的内存       
查看app运行时的内存占用情况，android开发工具提供了一个命令。

### 二、虚拟机内存（Dalvik Heap）

### 三、Native内存

http://www.programering.com/a/MDNyEzNwATg.html   
http://stackoverflow.com/questions/2298208/how-do-i-discover-memory-usage-of-my-application-in-android     
https://developer.android.com/studio/profile/investigate-ram.html#LogMessages
https://developer.android.com/training/articles/memory.html#Android
