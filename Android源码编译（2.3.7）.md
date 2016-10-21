### 编译环境

**操作系统**
目前只支持Ubuntu和Mac。根据官网描述，编译不同版本的源码，操作系统版本还不一样，同时注意是否要64系统。

考虑到方便，建议还是使用Ubuntu，用虚拟机安装需要版本。根据要编译的代码的版本，选择合适版本Ubuntu的镜像下载，安装虚拟机即可。我是编译2.3.7的版本源码，下载的是Ubuntu 12.04版本镜像。

**环境配置**
* Java        
Java的配置要注意是官方Jdk还是OpenJdk，另外还是注意版本，详细看官方描述。我使用是的官方JDK1.6，到Oracle官网下载bin文件。怎么安装bin文件，详细步骤如下：

修改文件/etc/profile，加入：
export JAVA_HOME=/usr/jdk1.6.0_45
export PATH=$PATH:$JAVA_HOME/bin

在命令行配置（本质就是创建符号链接，在不同版本JAVA之前切换）：
sudo update-alternatives --install /usr/bin/java java   /usr/jdk1.6.0_45/bin/java 300
sudo update-alternatives --install /usr/bin/javac javac /usr/jdk1.6.0_45/bin/javac 300
（  --install <link> <name> <path> <priority>
    [--slave <link> <name> <path>] ...
                           在系统中加入一组替换项.）
sudo update-alternatives --config java
sudo update-alternatives --config javac
（  --config <name>          列出 <名称> 替换组中的可选项，并就使用其中
                                 哪一个，征询用户的意见.）
* 依赖组件       
依赖组件看按照官网描述，就可以了。遇到了一个问题就是其中一个组件的安装有问题，解决如下。
* GCC G++       
Ubuntu12.04自带的gcc、G++版本是4.6，代码会编译不过。要使用4.4版本，安装命令如下：
* 其他     

### 下载源码

### 编译源码
遇到的问题
lib32z-dev没有安装
gcc-multilib g++-multilib 要使用4.4版本 sudo apt-get install g++-4.4-multilib

### 运行镜像
