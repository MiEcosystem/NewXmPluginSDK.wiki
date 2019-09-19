FastVideo 使用说明
ApiLevel 62

一、视频播放
	接口 XmPluginHostApi
	创建一个播放实时流的视图 返回操作视图的接口
 
     /**
     * 
     * 创建一个播放视频流的播放视图
     *
     * @param context
     * @param original 父容器
     * @param useHard  是否优先使用硬解码
     * @param type     视频流编码类型 1==h264 2==h265
     * @return
     * @see com.xiaomi.smarthome.camera.VideoFrame
     */
	public abstract XmVideoViewGl createVideoView(Context context, FrameLayout original, boolean useHard, int type);
	
	使用例子：		
        FrameLayout.LayoutParams lp = new FrameLayout.LayoutParams(FrameLayout.LayoutParams.MATCH_PARENT,
                FrameLayout.LayoutParams.MATCH_PARENT);
        FrameLayout layout = new FrameLayout(activity());
      
        mVideoView = XmPluginHostApi.instance().createVideoView(activity(), layout, true, VideoFrame.VIDEO_H264);
		
		layout就是需要显示视频的视图（可以是New的也可以是在XML布局中的）
 
	创建一个播放Mp4的视图 返回操作视图的接口
    /**
     *
     * 创建一个用来播放本地Mp4的视图 返回操作视图的接口
     *	Mp4播放的控制 XmVideoViewGl getMp4Player() 方法会返回一个Mp4控制的接口
     * @param context
     * @param original 父容器
     * @param useHard  true MediaPlayer播放mp4，false 使用ffmpeg 播放mp4
     * @return
     */
   public abstract XmVideoViewGl createMp4View(Context context, FrameLayout original, boolean useHard);

   使用例子：
		FrameLayout.LayoutParams lp = new FrameLayout.LayoutParams(FrameLayout.LayoutParams.MATCH_PARENT, FrameLayout.LayoutParams.MATCH_PARENT);
        FrameLayout layout = new FrameLayout(activity());    
        XmVideoViewGl xmVideoViewGl = XmPluginHostApi.instance().createMp4View(activity(), layout, true);    
        XmMp4Player xmMp4Player = xmVideoViewGl.getMp4Player();
		xmVideoViewGl 用来操作视频播放相关功能
		xmMp4Player 用来控制Mp4相关功能
		layout 就是要显示的视图 需要是FrameLayout
	如果手机本身支持Mp4中视频流的播放，useHard填充true  手机本身不支持Mp4中视频流的播放(低版本手机不支持h265)，useHard填充false
	
	
二、畸变纠正 
	如果设备无法进行畸变纠正SDK提供基础的畸变纠正功能,在提供VideoFrame 时候该构造函数需要传递插件需要的畸变类型
	 
	//0不畸变纠正 1 畸变纠正无时间水印 2畸变纠正有时间水印
    public static final int DISTORT_NONE = 0;
    public static final int DISTORT_ALL = 1;
    public static final int DISTORT_PART = 2;
	     /**
     * 发送视频流
     *
     * @param data        数据
     * @param frameNumber 帧序号
     * @param frameSize   大小
     * @param width       宽
     * @param height      高
     * @param timestamp   时间戳
     * @param videoType   视频流编码1:h264 2:h265
     * @param isIFrame    是否是I帧
     * @param distrot     畸变的状态
     * @param isReal      是否是实时流
     */
    public VideoFrame(byte[] data,
                      long frameNumber, int frameSize,
                      int width, int height,
                      long timestamp, int videoType, boolean isIFrame, int distrot, boolean isReal) {
					  }

   /**
     * 如果畸变纠正有范围不需要纠正 （用于纠正后实时流时间戳显示问题）
     *
     * @param x 相对于左上角X轴
     * @param y 相对于左上角Y轴
     */
    public void setDistort(float x, float y) {
        mDistortX = x;
        mDistortY = y;
    }					  


三、Mp4的合成
1.Mp4Record  合成时候视频流支持（h264/h265） 音频支持（aac）如果设备传递过来的是其他音频格式需要插件自己转换成aac
初始化时候需要提供 mp4合成的参数
    /**
     * 
     * @param fileName 合成Mp4的文件全路径
     * @param videoType 视频流类型(h264-h265) @see H264Decoder
     * @param width 视频流宽度
     * @param height 视频流高度
     * @param audioSample 音频采样率
     */
  public void startRecord(String fileName, int videoType, int width, int height, int audioSample);
     /**
     * 
     * @param data 写入的视频流数据(一帧)
     * @param length (数据长度)
     * @param isIFrame （是否是I 帧）
     * @param time 时间戳
     */
  public  void writeVideoData(byte[] data, int length, boolean isIFrame, int time);
  
   /**
     * 写入音频数据
     * @param data 数据
     * @param length 数据长度
     */
  public  void writeAAcData(byte[] data, int length);
  
  /**
     * 结束录制
     * @param listener 结果回调是否录制成功
     */
  public void stopRecord(final IRecordListener listener);

四、Mp4的播放
	SDK提供了两种Mp4播放模式(FFmpeg播放、MediaPlayer播放)
	1.MediaPlayer 播放：
	
	使用VideoGlSurfaceView 进行渲染,初始化的时候需要使用 VideoPlayerRender进行解码相关
	
	2.FFmpeg播放: 手机本身不支持Mp4中视频流的播放(低版本手机不支持h265)
	使用VideoGlSurfaceView 进行渲染,初始化的时候需要使用 VideoPlayerFFmpeg进行解码相关

## 微信推送接入说明

### 背景

针对微信推动报警视频，米家目前提供接口给三方，简化了原来的接入方式，实现简单。

*注：目前微信推送不支持分享设备，使用接口前请先判断是否为主人设备，否则无法收到微信报警推送。判断主人设备已经提供接口：* 

```java
/* ApiLevel:10 是否主人设备 */ 
public boolean isOwner();
```

[参考链接](https://iot.mi.com/new/guide.html?file=05-%E7%B1%B3%E5%AE%B6%E6%89%A9%E5%B1%95%E7%A8%8B%E5%BA%8F%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97/01-Android%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97/02-%E5%BC%80%E5%8F%91%E6%96%B0%E7%9A%84%E7%B1%B3%E5%AE%B6%E6%89%A9%E5%B1%95%E7%A8%8B%E5%BA%8F)

### 微信接入完整过程

1. 打开微信推送开关

   ![](http://cdn.cnbj0.fds.api.mi-img.com/miio.files/commonfile_png_7c5468160a2c8e46bdfb8ae1c3251e09.png)

2. 开始绑定微信 

   ![](http://cdn.cnbj0.fds.api.mi-img.com/miio.files/commonfile_png_68cd97d7fa656ef5b0e72e19dd2b712e.png)

3. 绑定微信

   ![](http://cdn.cnbj0.fds.api.mi-img.com/miio.files/commonfile_png_65c201d7b689a89ccb6a2d85ae9f129e.png)

4. 生成二维码，打开微信

   ![](http://cdn.cnbj0.fds.api.mi-img.com/miio.files/commonfile_png_670e4bd6ebad041f2f5f4361c957584a.png)

5. 从相册选择二维码  

   ![](http://cdn.cnbj0.fds.api.mi-img.com/miio.files/commonfile_png_015a42310fbc55b73d7cce44e96f3345.png)

6. 选择关注即可成功打开微信推送

   ![](http://cdn.cnbj0.fds.api.mi-img.com/miio.files/commonfile_png_b9494d1ee938eac9a6683cff0b75415a.png)

   ### 接入接口共两个

   1. 开启和关闭微信推送报警视频，注意：两个接口API Level均>=88.

      |         类         | XmPluginHostApi                                              |
      | :----------------: | ------------------------------------------------------------ |
      |        接口        | void setWxPush(Activity   activity, String model, String did, boolean push, int bindcode,   Callback<Boolean> callback); |
      |        参数        | activity    当前Activity   model    设备model   did       设备did   push     开关设定值   bindcode 绑定微信账号启动界面传入的code   callback  绑定结果回调 |
      | 说明（***重要***） | 1. Activity 可以使用XmPluginBaseActivity提供的activity()接口来获取Activity  2. bindcode 微信推送生效需要两个条件   a.小米账号是否绑定微信   b.小米账号是否关注公众号setWxPush接口会判断如果小米账号没有绑定微信，会进入绑定页面，在绑定后微信后返回到原来插件界面，第三方需要在onActivityResult里使用bindcode来判定微信绑定成功与否，如果绑定成功需要再次调用setWxPush一次，进入绑定微信公众号。3. callback共两个回调，如果是跳转到微信绑定或微信公众号绑定界面，不会回调onSuccess；如果没有界面的跳转（即满足微信推动生效的两条件），会回调onSuccess。设置失败均会回调onFailure。   注意：onSuccess回调的result始终为true，如果涉及UI的开关状态显示切换，请根据传入的push值来设定。void onSuccess(Boolean result);    void onFailure(int code, String error); |

   1. 获取微信推送开关状态

      | 类                    | XmPluginHostApi                                              |
      | --------------------- | ------------------------------------------------------------ |
      | 接口                  | void   getWxPushSwitchState(String model, String did, final Callback<Boolean>   callback); |
      | 参数                  | model    设备model   did       设备did   callback  请求开关状态结果回调 |
      | 说明   （***重要***） | 1.  可以使用该接口来初始化微信开关的UI   2. callback共两个回调   /* 获取成功，result为开关状态*/      void onSuccess(Boolean result);   /* 获取失败*/    void onFailure(int code, String error); |