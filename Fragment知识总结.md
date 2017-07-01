### Fragment的getContext()方法

在api23中，Fragment类引入了mHost

//Activity this fragment is attached to.

FragmentHostCallback mHost;

同时引入了Fragment.getContext()方法用于获取Fragment依附的Activity的Context
# 知识搜集
[如何在Fragment中使用上下文Context](http://www.tuicool.com/articles/umqu2ae)

总结：引用Activity的Context变量会一直保存，反复开启这个Activity会导致同时又很多Activity引用，所以使用Application的Context而不是Activity的Context