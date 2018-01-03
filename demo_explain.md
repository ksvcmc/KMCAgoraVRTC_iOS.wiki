# demo1.0接口说明
在demo中，我们将魔方连麦SDK和金山推流SDK集成到一起，共同完成推流 + 连麦的功能。   

实现思路为:  
以金山推流SDK为主体，将连麦功能封装为推流的一个模块

通过继承KSYGPUStreamerKit，调用KMCAgoraVRTC接口进行封装的demo目录下source的kit。

因此，demo功能包含推流SDK的全部功能 + 连麦功能。   
并且，demo内连麦功能和推流功能互不影响, 可独立的控制。

## 推流
1. 开始推流 
```java
- (void) startStream: (NSURL*)     url;
```

2. 停止推流
```java
- (void) stopStream;
```

## 连麦
1. 开始连麦
```java
- (void)joinChannel:(NSString *)channelName;
- (void)startRtcView;
```

2. 停止连麦
```java
-(void)leaveChannel;
- (void)stopRTCView;
```

## 连麦窗口设置
详情见[[连麦窗口设置|https://github.com/ksvcmc/KMCAgoraVRTC_iOS/wiki/window_rect]]