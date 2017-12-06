# 连麦窗口大小设置

## 默认模式
  两人视频连麦时，demo默认为大小窗口的形式展示画面。 
  大窗口为主播窗口，小窗口为辅播窗口。

  初始化kit。

  KSYAgoraStreamerKit* _kit = [[KSYAgoraStreamerKit alloc] initWithDefaultCfg:self];
 
1. 小窗口的位置和大小可以通过以下方法设置
  ```
      _kit.winRect = CGRectMake(0.6, 0.6, 0.3, 0.3);//设置小窗口属性  (屏幕范围（0~1));
  ```
2. camera窗口的尺寸和位置可以通过以下方法设置
  ```
      _kit.camRect = CGRectMake(0.0, 0.0, 1.0, 1.0);//设置camera窗口的位置和大小，这里设置成全屏显示(屏幕范围（0~1）)
  ```
3. 主窗口和小窗口切换
  ```
      _kit.selfInFront  = NO ，主窗口显示主播。
      _kit.selfInFront  = YES，主窗口显示辅播。
   ```

## demo中连麦窗口融合方法说明
   
   1. 图像融合方法  
      连麦时本地和remote图像使用金山推流SDK的[[KSYGPUPicMixer|https://github.com/ksvc/KSYLive_iOS/wiki/picMixer]]进行融合。   

      主要与以下几点:

      将多个图层的内容进行叠加, 每个图层用index[0~n] 作为标示

      叠加顺序为0层在最下层, index越大在更上层

      可以每个图层分别指定位置和大小

      可以每个图层分别制定透明度

      可以动态交换图层

      可以动态刷新图层内容(支持视频)

      输出的刷新率 与 masterLayer 保持一致

      请参考kit以下方法：
      ```
         - (void) setMixerMasterLayer:(NSInteger)idx;
         - (void) addPic:(GPUImageOutput*)pic ToMixerAt: (NSInteger)idx Rect:(CGRect)rect;
      ```

   2. 视频图像裁剪 

      请参考kit以下方法：  
      ```
          // 居中裁剪
         -(CGRect) calcCropRect: (CGSize) camSz to: (CGSize) outSz;
          // 对 inSize 按照 targetSz的宽高比 进行裁剪, 得到最大的输出size
         -(CGSize) calcCropSize: (CGSize) inSz to: (CGSize) targetSz;
      ```
    
    3. 视频屏幕旋转切换

       请参考kit以下方法：  
          ```
             // 根据朝向, 判断是否需要交换宽和高
             - (CGSize) getDimension: (CGSize) sz byOriention: (UIInterfaceOrientation) ori;
             - (void) updatePreDimension;
      
 
   