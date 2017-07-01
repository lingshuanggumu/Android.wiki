### 如何在Fragment中使用上下文Context
[参考](http://www.tuicool.com/articles/umqu2ae)
### Fragment的getContext()方法

在api23中，Fragment类引入了mHost

//Activity this fragment is attached to.

FragmentHostCallback mHost;

同时引入了Fragment.getContext()方法用于获取Fragment依附的Activity的Context