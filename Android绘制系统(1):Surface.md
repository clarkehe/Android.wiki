Android绘制系统比较复杂，核心是surfaceFlinger（有很多有经验的开发人员不认识这个独立服务进程），还有很多的概念（类）。从去年就开始断断续续看了一些源码与别人写博客文章，有了一个大概的了解。但不太全面，有细节也不够深入。只能边了解一点，边记录一点，后面再慢慢的串起来。先从Surface讲起吧。

Surface在Android的绘制系统是一个承上启下的类。上向View提供画布Canvas，下向surfaceFlinger提供可显示的缓存。在surfaceFlinger眼中是没有View这些概念的，它只关心图像缓存。View树绘制出来的图像通过Surface提交给了surfaceFlinger进行合成显示。

在Java层，Surface有两个核心的接口：lockCanvas和unlockCanvasAndPost。lockCanvas返回一个Canvas供View进行绘制，unlockCanvasAndPost则提交绘制的结果。

再看看C++层的Surface。

反射方法创建Surface([android_view_Surface.cpp](http://androidxref.com/5.0.0_r2/xref/frameworks/base/core/jni/android_view_Surface.cpp)）
```
jobject android_view_Surface_createFromIGraphicBufferProducer(JNIEnv* env,
        const sp<IGraphicBufferProducer>& bufferProducer) {
    if (bufferProducer == NULL) {
        return NULL;
    }
     
    //Native层Surface的创建，构造参数有一个非常关键的：bufferProducer
    sp<Surface> surface(new Surface(bufferProducer, true));
    if (surface == NULL) {
        return NULL;
    }

    //调用JAVA层Surface的构造方法，Java层是Surface只是一个壳，通过一个long型值引用Native层的Surface
    jobject surfaceObj = env->NewObject(gSurfaceClassInfo.clazz,
            gSurfaceClassInfo.ctor, (jlong)surface.get());
    if (surfaceObj == NULL) {
        if (env->ExceptionCheck()) {
            ALOGE("Could not create instance of Surface from IGraphicBufferProducer.");
            LOGE_EX(env);
            env->ExceptionClear();
        }
        return NULL;
    }
    surface->incStrong(&sRefBaseOwner);
    return surfaceObj;
}
```

