参考wiki[Android实现简单音乐播放器(MediaPlayer)](http://www.cnblogs.com/wsine/p/5177372.html)
1.新建一个继承自Service的MusicService，在类中定义个MyBinder，有一个方法用于返回MusicService本身，在重载onBind()方法的时候返回
2.在MusicService中，声明一个MediaPlayer变量，进行设置歌曲路径
  public static MediaPlayer mp = new MediaPlayer();
  public MusicService(){
      mp.setDataSource();
      mp.prepare();
  }
3.设计一些歌曲播放、暂停、退出相应的逻辑
public void playOrPause(){
   if(mp.isPlaying()){
      mp.pause();
   } else {
      mp.start();
   }
}
public void stop(){
   if(mp != null){
      mp.stop();
      try{
          mp.prepare();
          mp.seekTo(0);
      } catch(Exception e){
          e.printStackTrace();
      }
   }
}
public void nextMusic(){
   if(mp != null && musicIndex < 3){
      mp.stop();
      try{
         mp.reset();
         mp.setDataSource(...);
         mp.prepare();
         mp.seekTo(0);
         mp.start();
      } catch(Exception e) {
         e.printStackTrace();
      }
   }
}
3.注册MusicService并赋予权限，允许读取外部存储空间
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
4.在MainActivity中声明ServiceConnection，调用bindService保持与MusicService通信，通过intent的事件进行通信，在onCreate()函数中绑定Service
private ServiceConnection sc = new ServiceConnection(){
     @Override
     public void onServiceConnected(ComponentName componentName, IBinder iBinder){
     }

     @Override
     public void onServiceDisconnected(ComponentName componentName){
     }
}

private void bindServiceConnection(){
     Intent intent = new Intent(MainActivity.this, MusicService.class);
     startService(intent);
     bindService(intent, sc, this.BIND_AUTO_CREATE);
}