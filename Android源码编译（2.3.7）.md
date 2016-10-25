### 编译环境

**操作系统**        
源码是交叉编译，要选择编译的平台，现在只支持Ubuntu和Mac系统，Windows系统不支持。可能在Windows系统下编译，要配置的东西比较多，官方也没有给出指引。根据官网描述，编译不同版本的源码，要注意两个方面：操作系统版本、是否要64位系统。

考虑到方便，建议还是使用Ubuntu系统，用虚拟机安装指定版本。我是编译2.3.7源码，下载的是Ubuntu 12.04 64位版本镜像，安装在虚拟机上。

还有一个坑，要提前说下，就是为下载源码准备的磁盘空间一定要足够大，特别是下载4.0+的源码；再加上编译占用的空间，至少要做准备200GB左右的空间。我开始只准备了50G的空间，就去下载4.4的代码，空间占满了，代码还没下载完，只能改成下载2.3.7的代码。

**环境配置**
* Java        
Java的配置要注意是官方Jdk还是OpenJdk，另外还是注意版本，详细看官方描述。我使用是的官方JDK1.6，到Oracle官网下载bin文件。怎么安装bin文件，详细步骤如下：

修改文件/etc/profile，加入：
```
export JAVA_HOME=/usr/jdk1.6.0_45
export PATH=$PATH:$JAVA_HOME/bin
```
在命令行配置（本质就是创建符号链接，在不同版本JAVA之前切换）：
```
sudo update-alternatives --install /usr/bin/java java   /usr/jdk1.6.0_45/bin/java 300
sudo update-alternatives --install /usr/bin/javac javac /usr/jdk1.6.0_45/bin/javac 300
（  --install <link> <name> <path> <priority>
    [--slave <link> <name> <path>] ...
                           在系统中加入一组替换项.）
sudo update-alternatives --config java
sudo update-alternatives --config javac
（  --config <name>          列出 <名称> 替换组中的可选项，并就使用其中
                                 哪一个，征询用户的意见.）
```
* 依赖组件       
依赖组件看按照官网描述，就可以了。遇到了一个问题就是其中一个组件的安装有问题，解决如下。
安装libgl1-mesa-glx:i386，会有提示，但不能安装libgl1-mesa-dri:i386，否则会导致ubuntu不能正常启动（http://bbs.chipspark.com/forum.php?mod=viewthread&tid=7958）。

* GCC G++       
Ubuntu12.04自带的gcc、G++版本是4.6，代码会编译不过。要使用4.4版本，安装命令如下：
```
sudo apt-get install gcc-4.4 g++-4.4
#在/usr/bin目录
sudo mv gcc gcc.bak
sudo mv g++ g++.bak
sudo ln -s gcc gcc-4.4
sudo ln -s g++ g++-4.4
```
* 其他     
问题：/usr/bin/ld: cannot find -lz collect2: ld returned 1 exit status     
解决：sudo apt-get install libz-dev       

问题：MediaScanner.cpp中有几处const char *转char *编译报错
解决：修改源码（大概有4、5处）

### 下载源码

### 编译源码
遇到的问题
lib32z-dev没有安装
gcc-multilib g++-multilib 要使用4.4版本 sudo apt-get install g++-4.4-multilib

### 运行镜像
http://stackoverflow.com/questions/4841908/sdl-init-failure-reason-is-no-available-video-device

http://androidforums.com/threads/guide-how-to-flash-a-nexus-factory-image-manually.706533/