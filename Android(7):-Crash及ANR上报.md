Crash的捕捉有助于监控程序Crash率，同时通过捕捉Crash的堆栈信息来定位问题并修复。
Android中捕捉异常信息，通过系统提示的接口就可以了。代码大概如下：
```java
public class CatchCrash {
    private final   static String TAG = "CatchCrash";
    private static  Thread.UncaughtExceptionHandler defaultUncaughtExceptionHandler;

    public static void catchUnhandledException(){
        defaultUncaughtExceptionHandler = Thread.getDefaultUncaughtExceptionHandler();
        Thread.setDefaultUncaughtExceptionHandler(new CustomUncaughtExceptionHandler());
    }

    private static class CustomUncaughtExceptionHandler implements Thread.UncaughtExceptionHandler {
        @Override
        public void uncaughtException(Thread thread, Throwable ex) {
            Log.e(TAG, "***-------------");
            ex.printStackTrace();
            Log.e(TAG, "uncaughtException, thread:" + thread.getName() + ", ex:" + ex.toString());
            Log.e(TAG, "***-------------");
            defaultUncaughtExceptionHandler.uncaughtException(thread, ex);
        }
    }
}

```
我们写一段代码，故意制造Crash, 就可以看到打印的日志信息，在实际项目，需要这些信息和其他的一些信息一起打包上报到Crash平台。
```java
    findViewById(R.id.makeCrashBut).setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View v) {
            new Thread(new Runnable() {
                @Override
                public void run() {
                    String test = null;
                    Log.d("test", "" + test.length());
                }
            }).start();
        }
```
```
08-10 20:34:53.758 15317-15457/com.sample E/CatchCrash: ***-------------
08-10 20:34:53.759 15317-15457/com.sample W/System.err: java.lang.NullPointerException: Attempt to invoke virtual method 'int java.lang.String.length()' on a null object reference
08-10 20:34:53.760 15317-15457/com.sample W/System.err:     at com.sample.crashreport.TestCrashActivity$2$1.run(TestCrashActivity.java:32)
08-10 20:34:53.760 15317-15457/com.sample W/System.err:     at java.lang.Thread.run(Thread.java:818)
08-10 20:34:53.761 15317-15457/com.sample E/CatchCrash: uncaughtException, thread:Thread-11103, ex:java.lang.NullPointerException: Attempt to invoke virtual method 'int java.lang.String.length()' on a null object reference
08-10 20:34:53.761 15317-15457/com.sample E/CatchCrash: ***-------------
```

ANR是反应系统流畅度的，ANR的发生一定程度影响了用户的体验。ANR也是需要监控的指标。


https://github.com/SalomonBrys/ANR-WatchDog