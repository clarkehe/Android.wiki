RxJava是ReactiveX的JAVA实现。ReactiveX是一种编程模型，官网描述如下：
```
ReactiveX is a library for composing asynchronous and event-based programs by using observable sequences.
```
ReactiveX是进行异步处理的一个库，基于事件流，使用的是观察者模式。

讲解分析与使用RxJava的资料已经很多了，有一篇《[给 Android 开发者的 RxJava 详解](http://gank.io/post/560e15be2dca930e00da1083)》写的不错，可以参考下。这里谈下自己使用的体会与理解。

**使用RxJava来处理异步操作更方便，可以按照同步的方式来编码。**

举个例子，有一段代码逻辑，其实现分两步，先做一步，第一步完成后，获取其结果，进行第二步操作；第一步与第二步都是进行同步的处理。伪码如下：
```java
int funDoSomething(){
    int retValue = doStep1();
    int result   = doStep2(retValue);
    return result;
}
```
这样的代码逻辑看起来很清楚。如果第一步操作是异步，调用doStep1不能同步返回结果，这个代码该怎么写。
```java
int funDoSomething(){
   
}
```

http://www.jcodecraeer.com/a/anzhuokaifa/androidkaifa/2016/0429/4196.html
http://reactivex.io/intro.html
http://blog.csdn.net/lzyzsd/article/details/44094895
https://gank.io/post/560e15be2dca930e00da1083
http://www.jianshu.com/p/0f926fda682b
http://codethink.me/2015/05/09/intro-of-rxjava/