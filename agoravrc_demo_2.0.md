# 连麦版本demo2.0

KSYMultiAgoraStreamerKit 接口说明

## 1.1 初始化
```
 /**
  @abstract 初始化方法
  @discussion 创建带有默认参数的 kit
  @warning kit只支持单实例推流，构造多个实例会出现异常
  */
- (instancetype) initWithDefaultCfg:(id<KMCRtcDelegate>)delegate token:(NSString *)token;
```

## 1.2 频道
```
/*
 @abstract 加入通道
 */
-(void)joinChannel:(NSString *)channelName;
```
```
/*
 @abstract 离开通道
 */
-(void)leaveChannel;
```
## 1.3 连麦视图
```
/*
 @abstract 开始连麦view
 */
- (void)startRtcView;
```
```
/*
 @abstract 停止连麦view
 */
- (void)stopRTCView;
```
通过AgoraRtcEngineDelegate 的代理方法

```
/**
 *  Event of remote user offlined
 *
 *  @param engine The engine kit
 *  @param uid    The remote user id
 *  @param reason Reason of user offline, quit, drop or became audience
 */
- (void)rtcEngine:(AgoraRtcEngineKit *)engine didOfflineOfUid:(NSUInteger)uid reason:(AgoraRtcUserOfflineReason)reason;
```
调用下边的方法，把根据的uid 并且更新视图

```
/*
 @abstract 加入itemId 并更新图层
 */
- (void)addItemId:(NSUInteger)itemId;
/*
 @abstract 删除itemId 并更新图层
 */
- (void)removeItemId:(NSInteger)ItemId;
```

##1.4支持自定义主播端与连麦端视图大小自定义
```
//屏幕按百分比分配（0-1）

_kit.otherRemoteRect = CGRectMake(0, 0, 0.2, 0.2);//设置连麦端视图

_kit.camRect = CGRectMake(0.6, 0.03, 0.36, 0.36); //设置主播端

```

## 1.5 连麦1v1PK

### 1.1开启与关闭

```
/*
 @abstract enablePK YES 为 打开1v1 pk 模式  NO 关闭
 */
@property (nonatomic,assign) BOOL enablePK;
```
### 1.2 自定义背景
```
_kit.customViewRect = CGRectMake(0, 0, 1, 1);//设置大小

_kit.customViewLayer = 1;//设置图层 （0，1，2，3），图层从底部到顶部

UIView * customView = [self createPKBg];//创建背景

[_kit.contentView addSubview:customView];//加入背景

```

## 1.6 主播端与连麦端窗口切换

```
/*
 @abstract enableSwitch 默认为NO YES 为自己采集图像在后面， No 对方采集图像在后面
 */
@property (nonatomic,assign) BOOL enableSwitch;

```

## 1.7 水印接口设置
```
UIView *view = [[UIView alloc]initWithFrame:CGRectMake(0, 0, 100, 100)];
    view.backgroundColor =[UIColor redColor];[_kit.waterView addSubview:view];
 _kit.waterViewRect = CGRectMake(0.5, 0.5, 0.3, 0.3);
 _kit.enableWater = YES;
    
```
## 1.8 默认图层说明

### 1.1 当前只有主播自己
     画面只显示主播自己，图层大小为（0，0，1，1）
### 1.2 当前有2人（包括主播自己）
     连麦端图层大小 ->（0，0，1，1）
     主播端图层大小 ->（0.6, 0.03, 0.36, 0.36）
### 1.3 当前有3人（包括主播自己）
     连麦端1图层大小 ->（0，0，0.5，0.5）
     连麦端2图层大小 ->（0.5，0，0.5，0.5）
     主播端图层大小 ->（0.25, 0.5, 0.5, 0.5）
### 1.4 当前有4人（包括主播自己）
     连麦端1图层大小 ->（0，0，0.5，0.5）
     连麦端2图层大小 ->（0.5，0，0.5，0.5）
     连麦端3图层大小 ->（0，0.5，0.5，0.5）
     主播端图层大小 ->（0.5, 0.5, 0.5, 0.5）

### 1.5 当前超过5个人（包括主播自己）
     界面与四人画面相同，不显示第五个人
### 1.6 人数控制
     需要开发者自己在业务层做控制。
     服务器沟通做一个人数的接口限制逻辑。
     以上demo可以参考KSYMultiAgoraStreamerKit代码的写法。
     自己定义人数和图层大小，以及控制逻辑。

