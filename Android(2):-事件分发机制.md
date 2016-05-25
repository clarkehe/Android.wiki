这个是同事nibble总结的事件分发流程，比较清楚了。清楚了事件流转机制对处理一些特殊的交互场景比较有用。
![事件分发流程图](https://github.com/clarkehe/work/blob/master/doc/android_event_dispatch.png)

事件分发机制有两个关键点：
第一个关键点在ViewGroup。事件是从布局树的根结点DecorView开始分发的，DecorView就是一个ViewGroup。
ViewGroup处理事件的函数是：dispatchTouchEvent。ViewGroup可通过回调函数onInterceptTouchEvent来拦截当前事件；如果拦截了，事件不会再分发给当前ViewGroup的子View。不拦截，则一层一层向下分发，一直找到愿意处理这个事件的View。


