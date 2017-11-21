## RTMP推流模块的代码示例

>该模块包括C层代码与JAVA层代码。C代码实现了RTMP推流的主要逻辑，JAVA代码与其他模块进行链接，进行音视频数据流的传递，并提供kit层接口。

### 推流接口说明

UnionPublisher模块中可任意添加私有的推流协议，您只需要实现[UnionPublisher][1]协议即可。

工程中提供了下面支持的推流协议包括：

* [rtmp - 基于librtmp开发](https://ksvc.github.io/UnionMobileStreaming_Android/docs/reference/org/opencdnunion/media/streamer/publisher/package-summary.html)



### 1. 参数设置

#### 1.1 音视频参数设置

publisher模块链接到整个推流的pipe中，音视频format由编码器生成并传递到publisher中。

````
@Override
    protected int doFrameAvailable(AVPacketBase packet) {
        int type = AVConst.UNION_MEDIA_TYPE_VIDEO;
        if (packet instanceof AudioPacket) {
            type = AVConst.UNION_MEDIA_TYPE_AUDIO;
            if ((packet.flags & AVConst.FLAG_CODEC_CONFIG) != 0) {
                AudioEncodeConfig cfg = ((AudioPacket) packet).cfg;

                mPublisherWrapper.setAudioEncCfg(cfg.codecId, cfg.profile,cfg.sampleFmt,
                        cfg.sampleRate, cfg.channels, cfg.bitrate / 1000);
            }
        } else if (packet instanceof ImgPacket) {
            if ((packet.flags & AVConst.FLAG_CODEC_CONFIG) != 0) {
                VideoEncodeConfig cfg = ((ImgPacket) packet).cfg;

                mPublisherWrapper.setVideoEncCfg(cfg.codecId, cfg.profile, cfg.pixFmt,
                        cfg.width, cfg.height, cfg.bitrate / 1000, cfg.frameRate, cfg.iFrameInterval);
            }
        }
        return mPublisherWrapper.sendPacket(type, packet.buf, packet.buf.limit(), packet.dts,
                packet.pts, packet.flags);
    }
````

#### 1.2 自定义metaData设置
````
/**
 * add user define string meta data info
 * @param key meta data key
 * @param value meta data key
 */
public void addMetaOption(String key, String value);

/**
 * add user define double meta data info
 * @param key meta data key
 * @param value meta data key
 */
public void addMetaOption(String key, double value);

````

* 使用rtmp推流时，会将外部设置的metadata在onMetaData内容中发送
* 推流过程中设置videoEncCfg和audioEncCfg，publisher会重发一次metadata

### 2. 推流过程

#### 2.1 开始推流

````
/**
 * Start publisher.<br/>
 * Should be called on {@link #STATE_IDLE}.
 */
public boolean start(String url)
````

* 如果推流的协议为rtmp，则会在该方法中完成rtmp handshake、connect、publisher以及发送Metadata的动作；

#### 2.2 数据推送

* 使用rtmp协议推流时的注意事项：
	- 如果视频的编码格式为H.264或H.265，需要先传递SPS/PPS（packet的flags中含有UNION_AV_FLAG_CODEC_CONFIG），否则后面的视频编码数据不会发送
	- 视频数据需要标记当前帧是否为关键帧（packet的flags中含有UNION_AV_FLAG_KEY_FRAME），推流器内部不进行nal单元的解析
	- 对于H.264/H.265编码的视频数据，可以传入带起始码的nal单元(只支持四位的起始码即:00 00 00 01)，也可以传入带有长度的nal单元，推荐使用带有长度的nal单元
	- 在发送音频数据前，推流器会根据audioEncCfg组装Audio Sequence Header，所以请务必填充好audioEncCfg，外部不必再传入Audio Sequence Header的数据进行发送
	- 如果音频的编码格式为AAC，传入的数据请不要带有ADTS头，推流器内部不再解析AAC数据包

#### 2.3 结束推流

```
/**
* Stop publisher.<br/>
* Should be called on {@link #STATE_PUBLISHING}.
*/
public void stop();
```

### 3. 状态

#### 3.1 状态类型定义

|        定义    	 |       功能      |       说明    |
|:--------------:|:---------------:|:-------------|
| STATE_IDLE       | 空闲态    | publisher创建完成后即进入该状态 |
| STATE_STARTING   | 启动推流  | 调用startStream即进入该状态 |
| STATE_PUBLISHING | 正在推流  | 调用startStream返回成功后进入该状态 |
| STATE_STOPPING   | 推流结束  | 调用stopStream方法后进入该状态 |


#### 3.4 [错误原因][12]

具体的错误码详见:   https://ksvc.github.io/UnionMobileStreaming_Android/docs/reference/org/opencdnunion/media/streamer/publisher/Publisher.html