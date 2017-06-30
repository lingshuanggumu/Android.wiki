安装完成AndroidStudio之后，想编译从github上获取的工程，经常会遇到Gradle版本不一致，以及无法下插件的问题
# 项目的gradle设置及插件设置
参考：http://blog.csdn.net/u013347784/article/details/64440308
## a.gradle插件版本配置位置
project对应的build.gradle文件中
  buildscript{
    repositories{
      jcenter()
    }
    dependencies{
      classpath 'com.android.tools.build:gradle:1.2.3'
    }
  }
## b.gradle选择
在File->Settings->Gradle中设置"Use local gradle distribution"
Gradle home一般在C:/Users/xxx/.gradle/wrapper/dists目录下
Gradle插件位置: Android Studio Dir/gradle/m2repository/com/android/tools/build/gradle/xxx

## c.项目的gradle版本及插件设置
在File->Project Structure->Project中设置Gradle版本及Android Plugin Version
具体版本对应关系
Plugins version        Gradle Version
1.0.0-1.1.3            2.2.1-2.3
1.2.0.-1.3.1           2.2.1-2.9
1.5.0                  2.2.1-2.13
2.1.3-2.2.3            2.14.1+
2.3.0+                 3.3+

# 网络代理设置
使用android-studio-bundle-162.3934792-windows在Win7下安装时，为了更新sdk需要设置网络代理
但在Win10中没有必要设置，反而因为设置了而无法下载plugins