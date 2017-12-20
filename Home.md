# KMCAgoraVRTC_iOS 主页

## 1. 集成说明

客户可以先行下载demo, 执行
```
pod install
```
打开KMCAgoraVRTCDemo.xcworkspace演示demo查看效果

- 手动集成
将KMCAgoraVRTC.framework拖进工程，切换到xcode的**General**->**Embedded Binaries**位置，添加KMCAgoraVRTC.framework即可

- Cocoapod集成
```
pod 'KMCAgoraVRTC'
```

## 2. SDK使用指南
本sdk使用简单，初次使用需要在魔方服务后台申请token，用于客户鉴权，使用下面的接口鉴权
``` objective-c

-(instancetype)initWithToken:(NSString *)token
                    delegate:(id<KMCRtcDelegate>)delegate;
```

加入一个Channel

``` objective-c
-(void)joinChannel:(NSString *)channelName uid:(NSUInteger)uid;
```

离开一个Channel, T人可调用该API，

``` objective-c
-(void)leaveChannel;
```

视频前处理后使用下面的接口送入sdk

``` objective-c
-(void)ProcessVideo:(CVPixelBufferRef)buf timeInfo:(CMTime)pts;
```

远端视频数据回调

``` objective-c
@property (nonatomic, copy)RTCVideoDataBlock videoDataCallback;
``` 

远端音频数据回调

``` objective-c
@property (nonatomic, copy)RTCAudioDataBlock remoteAudioDataCallback;
```


本地音频数据回调

``` objective-c
@property (nonatomic, copy)RTCAudioDataBlock localAudioDataCallback;
```

本sdk需结合金山云推流sdk融合版使用，音视频的合成操作封装在KSYAgoraStreamerKit类中，已经开源，使用者可以参考KSYAgoraStreamerKit类的用法


## 3. 运行环境
支持的CPU架构：armv7, arm64, x86
