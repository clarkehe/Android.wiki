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

除了系统的BootClassLoader，我们用到的主是要DexClassLoader和PathClassLoader。他们都是从BaseCassLoder继承，在功能与使用上会有一点区别：        
* DexClassLoader可以加载jar/apk/dex，可以从SD卡中加载未安装的apk；      
* PathClassLoader只能加载系统中已经安装过的apk；   
   
我们安装到手机中APK包中的dex文件，都是通过PathClassLoader来加载的。安装与未安装在实现上有什么区别呢？
```
// DexClassLoader.java
public class DexClassLoader extends BaseDexClassLoader {
    public DexClassLoader(String dexPath, String optimizedDirectory,
            String libraryPath, ClassLoader parent) {
        super(dexPath, new File(optimizedDirectory), libraryPath, parent);
    }
}

// PathClassLoader.java
public class PathClassLoader extends BaseDexClassLoader {
    public PathClassLoader(String dexPath, ClassLoader parent) {
        super(dexPath, null, null, parent);
    }

    public PathClassLoader(String dexPath, String libraryPath,
            ClassLoader parent) {
        super(dexPath, null, libraryPath, parent);
    }
}
```
看源码，DexClassLoader比PathClassLoader多一个optimizedDirectory参数，这个参数有什么用。继续看源吗。
```
public BaseDexClassLoader(String dexPath, File optimizedDirectory,
            String libraryPath, ClassLoader parent) {
        super(parent);
        this.originalPath = dexPath;
        this.pathList = new DexPathList(this, dexPath, libraryPath, optimizedDirectory);
    }
```
optimizedDirectory会创建一个DexPathList。
```
    public DexPathList(ClassLoader definingContext, String dexPath,
            String libraryPath, File optimizedDirectory) {
        ……
        this.dexElements = makeDexElements(splitDexPath(dexPath), optimizedDirectory);
    }

    private static Element[] makeDexElements(ArrayList<File> files,
            File optimizedDirectory) {
        ArrayList<Element> elements = new ArrayList<Element>();
        for (File file : files) {
            ZipFile zip = null;
            DexFile dex = null;
            String name = file.getName();
            if (name.endsWith(DEX_SUFFIX)) {
                dex = loadDexFile(file, optimizedDirectory);
            } else if (name.endsWith(APK_SUFFIX) || name.endsWith(JAR_SUFFIX)
                    || name.endsWith(ZIP_SUFFIX)) {
                zip = new ZipFile(file);
            }
            ……
            if ((zip != null) || (dex != null)) {
                elements.add(new Element(file, zip, dex));
            }
        }
        return elements.toArray(new Element[elements.size()]);
    }

    private static DexFile loadDexFile(File file, File optimizedDirectory)
            throws IOException {
        if (optimizedDirectory == null) {
            return new DexFile(file);
        } else {
            String optimizedPath = optimizedPathFor(file, optimizedDirectory);
            return DexFile.loadDex(file.getPath(), optimizedPath, 0);
        }
    }

    /**
     * Converts a dex/jar file path and an output directory to an
     * output file path for an associated optimized dex file.
     */
    private static String optimizedPathFor(File path,
            File optimizedDirectory) {
        String fileName = path.getName();
        if (!fileName.endsWith(DEX_SUFFIX)) {
            int lastDot = fileName.lastIndexOf(".");
            if (lastDot < 0) {
                fileName += DEX_SUFFIX;
            } else {
                StringBuilder sb = new StringBuilder(lastDot + 4);
                sb.append(fileName, 0, lastDot);
                sb.append(DEX_SUFFIX);
                fileName = sb.toString();
            }
        }
        File result = new File(optimizedDirectory, fileName);
        return result.getPath();
    }
```
看源码，当optimizedDirectory为空时，则直接创建一个DexFile；不为空，则加载DexFile，并在optimizedDirectory目录生成DEX文件的缓存。      
  
原来在安装APK或我们手动加载DEX文件时，系统会对DEX文件进行处理(dexopt)，生成一个相应的缓存文件。加载class时，是从缓存文件中加载的。生成缓存的过程相对耗时。       

安装APK时，apk文件会原样copy到/data/app/包名目录，apk包中的dex文件，会在data/dalvik-cache目录生成缓存：
```
root@hammerhead:/data/app/com.xxx.xxx-3 # ls
base.apk
lib
```
```
root@hammerhead:/data/dalvik-cache/arm # ls -al | grep "xxx"                 
-rw-r--r-- system   all_a157 23200176 2016-06-02 18:18 data@app@com.xxx.xxx-3@base.apk@classes.dex
```

## 什么是分包及其问题？

## 分包的处理与ClassLoader？

## 自定义ClassLoader。