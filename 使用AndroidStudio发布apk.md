# 1.版本号设置
## a.Eclipse
在Eclipse中，修改版本号只需要在AndroidManifest.xml中的manifest标签节点中加入android:versionCode和android:versionName的值
即可设置应用版本号,代码如下：
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
package="cn.wangbaiyuan.translate"
android:versionCode="2"
android:versionName="1.1" >
## b.AndroidStudio
在AndroidStudio上修改AndroidManifest.xml内容没有效果，其版本号设置在build.gradle(Module:app)配置文件中完成。
build.gradle(Module:app)
defaultConfig
{
  versionCode 1
  versionName "1.0"
}

参数链接:http://blog.csdn.net/qishuo_java/article/details/51122559
# 2.使用adb命令查看应用版本号
adb shell dumpsys package xxx
输出信息中versionName就是应用版本号