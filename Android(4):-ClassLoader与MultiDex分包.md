## 1. 什么是ClassLoader?                
ClassLoader是虚拟机用来加载要执行的类。虚拟机在运行JAR或DEX中的代码时，可能会遇到未加载的类（一个类的相关代码只有从DEX文件加载到虚拟机才能执行），这时就需要ClassLoader来加载。在我们平时开发过程似乎是没有感受到ClassLoader的存在，其实它是无处不在的。每一个类都会有一个加载它的ClassLoader，看下面的代码：

```
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        final TextView view = new TextView(this);
        setContentView(view);

        String classLoaderStr = "Current Activity ClassLoader:";
        ClassLoader classLoader = getClassLoader();

        int i = 1;
        if (classLoader != null){
            Log.i(TAG, "[onCreate] classLoader " + i + " : " + classLoader.toString());

            classLoaderStr += "\r\n\r\n";
            classLoaderStr += (i + ". ");
            classLoaderStr += classLoader.toString();

            while (classLoader.getParent()!=null){
                classLoader = classLoader.getParent();

                i += 1;
                Log.i(TAG,"[onCreate] classLoader " + i + " : " + classLoader.toString());

                classLoaderStr += "\r\n\r\n";
                classLoaderStr += (i + ". ");
                classLoaderStr += classLoader.toString();
            }
        }
        view.setText(classLoaderStr);
    }
}
```
上面代码获取了当前Activity的ClassLoader及其父ClassLoader，运行结果如下：
```
  classLoader 1 : dalvik.system.PathClassLoader[DexPathList[[zip file "/data/app/com.sample-1/base.apk"],nativeLibraryDirectories=[/data/app/com.sample-1/lib/arm, /vendor/lib, /system/lib]]]     
  classLoader 2 : java.lang.BootClassLoader@8090c88
```
从例子我们可以知道，每一个类都有一个PathClassLoader和一个BootClassLoader，这两个类都是系统在运行APP时，自动帮助我们创建的。PathClassLoader有两个关键的属性：DexPathList和nativeLibraryDirectories。DexPathList保存了class文件的加载路径，一般都是从安装的APK文件中加载；nativeLibraryDirectories保存了so文件的加载路径。

## 2. Android下ClassLoader的实现
Android实现了一整套的ClassLoader机制，除了上面提到的PathClassLoader，还有其他的ClassLoader实现。不同ClassLoader又有什么区别？
![class loader](https://github.com/clarkehe/work/blob/master/doc/classloader.png)

什么是分包及其问题？

分包的处理与ClassLoader？

自定义ClassLoader.
