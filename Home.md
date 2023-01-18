# 接入：
支持设备：运行了 Android 6.0 以及以上系统的 Android 设备
接入方式：下载aar， 下载地址：
#### 步骤1：添加 SDK 到工程中
```
repositories {
   flatDir { dirs 'libs' }
}
dependencies {
   implementation (name:'YdAdSdk-1.0.0', ext:'aar')
} 
```
#### 步骤2: 文件兼容

如果您打包 App 时的 targetSdkVersion >= 24为了让 SDK 能够正常下载、安装 App 类广告，必须按照下面的步骤做兼容性处理。在 AndroidManifest.xml 中的 Application 标签中添加 provider 标签
```
<provider
 android:name="com.yd.sdk.common.install.YdFileProvider"
 android:authorities="${applicationId}.YdFileProvider"
 android:exported="false"
 android:grantUriPermissions="true">
 <meta-data
 android:name="android.support.FILE_PROVIDER_PATHS"
 android:resource="@xml/file_paths" />
```
需要注意的是 provider 的 authorities 值为 ${applicationId}.YdFileProvider，对于每一个开发者而言，这个值都是不同的，${applicationId} 在代码中和 Context.getPackageName() 值相等，是应用的唯一 id。

#### 步骤3: 初始化
请在您的的 Application 类的 onCreate() 回调中调用如下方法初始化 SDK。
##### 注意：如果需要在多个进程拉取广告，每个进程都需要初始化 SDK。
```
YdAdConfig builder = new YdAdConfig.Builder()
        .setDebugEnabled(true)
        .setAppId("您在开发者平台的APPID")
        .build();
YdAdSdk.init(getApplicationContext(), builder);
```
### 开屏：
#### 开屏广告简介
开屏广告以App启动作为曝光时机，提供5s的可感知广告展示。用户可以点击广告跳转到目标页面；或者点击右上角的“跳过”按钮，跳转到app内容首页。
##### 适用场景：开屏广告会在您的应用开启时加载，拥有固定展示时间（一般为5秒），展示完毕后自动关闭并进入您的应用主界面。
![开屏](https://si1.go2yd.com/get-image/16vHXRzDghz)
#### 主要 API
#### SplashAd
#### ads.splash.SplashAd
 方法名 | 方法介绍
-- | --
SplashAd(Activity context, String posId, SplashAdListener adListener) | 构造方法，广告相关状态会通过 adListener 通知开发者。参数说明：activity（展示广告的 activity）、posId（广告位 ID）、adListener（广告状态监听器）。
fetchAndShowIn(ViewGroup container) | 拉取并展示广告，广告内容被填充到 container 参数指向的 ViewGroup，该 ViewGroup 原有的内容会被清空。
fetchAdOnly() | 拉取广告，配合showAd使用，实现和fetchAndShowIn相同的功能。
showAd(ViewGroup container) | 展示广告，配合fetchAdOnly使用，实现和fetchAndShowIn相同的功能。
#### SplashAdListener
#### ads.splash.SplashAdListener
 方法名 | 方法介绍
-- | --
onNoAD(AdError adError) | 广告加载或展示过程中出错，AdError中包含了错误码和错误描述，具体错误码内容可参考错误码说明
onADDismissed() | 广告关闭时调用，可能是用户关闭或者展示时间到。此时一般需要跳过开屏的 Activity，进入应用内容页面
onADPresent() | 广告成功展示时调用，成功展示不等于有效展示（比如广告容器高度不够）
onADClicked() | 广告被点击时调用，不代表满足计费条件（如点击时网络异常）
onADTick(long millisUntilFinished) | 倒计时回调，返回广告还将被展示的剩余时间，单位是 ms
onADExposure() | 广告曝光时调用
onADLoaded(long expireTimestamp) | 广告加载成功的回调，在fetchAdOnly的情况下，表示广告拉取成功可以显示了。广告需要在System.currentTimeMillis<expireTimestamp前展示，否则在showAd时会返回广告超时错误。
onADLoadFail() | 广告加载失败的回调
#### 接入注意事项
 * 开屏全屏广告的显示区域其高度要与设备高度一致。
 * 开屏广告的显示区域其高度要大于设备高度的75%（建议值大于80%），开屏广告默认只在竖屏展示，横屏一般不满足尺寸要求。

#### 接入代码示例

```package com.yd.sdk.openadsdk;

import ads.splash.SplashAd;
import ads.splash.SplashAdListener;
import androidx.appcompat.app.AppCompatActivity;

import android.content.Intent;
import android.os.Bundle;
import android.view.ViewGroup;
import android.widget.FrameLayout;

import com.yd.sdk.common.utils.DensityUtil;
import com.yd.sdk.netWork.AdError;
import com.yd.sdk.openadsdk.databinding.ActivitySplashAdBinding;

public class SplashAdActivity extends AppCompatActivity implements SplashAdListener {
    private ActivitySplashAdBinding splashAdBinding;
    private boolean canJump;
    private int containerHeight;
    private String demoPosId = "abc0003214502567";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        containerHeight = getIntent().getIntExtra("height", DensityUtil.getScreenHeight());
        splashAdBinding = ActivitySplashAdBinding.inflate(getLayoutInflater());
        setContentView(splashAdBinding.getRoot());
        if (containerHeight < DensityUtil.getScreenHeight()) {
            ViewGroup.LayoutParams layoutParams = (ViewGroup.LayoutParams) splashAdBinding.splashContainer.getLayoutParams();
            layoutParams.height = containerHeight;
            splashAdBinding.splashContainer.setLayoutParams(layoutParams);
        }
        SplashAd splashAd = new SplashAd(this, demoPosId, this);
        SplashAd.testTabType = getIntent().getIntExtra("tab_type", -1);
                splashAd.fetchAndShowIn(splashAdBinding.splashContainer);
    }

    /**
     * 设置一个变量来控制当前开屏页面是否可以跳转，当开屏广告为普链类广告时，点击会打开一个广告落地页，此时开发者还不能打开自己的App主页。当从广告落地页返回以后，
     * 才可以跳转到开发者自己的App主页；当开屏广告是App类广告时只会下载App。
     */
    private void next() {
        if (canJump) {
            //进入首页
            try {
                Intent intent = new Intent(this, MainActivity.class);
                startActivity(intent);
            } catch (Exception e) {
                e.printStackTrace();
            }
            finish();
        } else {
            canJump = true;
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        canJump = false;
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (canJump) {
            next();
        }
        canJump = true;
    }


    @Override
    public void onADDismissed() {
        next();
    }

    @Override
    public void onNoAD(AdError var1) {
        next();
    }

    @Override
    public void onADPresent() {

    }

    @Override
    public void onADClicked() {

    }

    @Override
    public void onADTick(long millisUntilFinished) {

    }

    @Override
    public void onADExposure() {

    }

    @Override
    public void onADLoaded(long expireTimestamp) {

    }

    @Override
    public void onADLoadFail() {

    }
}
```
### 信息流：
#### 信息流广告简介
信息流广告包括图文和视频的多种样式，都可通过接入文档进行广告接入
#### 分类
#### 上文下图（图文/视频）;上图下文（图文/视频）;浮层标题在上（图文/视频）;浮层标题在下（图文/视频）;左文右图;组图
![大图上文下图](https://si1.go2yd.com/get-image/16vIUId6FOO) ![大图上图下文](https://si1.go2yd.com/get-image/16vIQawGTcr) 
![大图浮层](https://si1.go2yd.com/get-image/16vI9cJBoHP) ![大图浮层下](https://si1.go2yd.com/get-image/16vIO1CoZb0) 
![小图左文右图](https://si1.go2yd.com/get-image/16vIXqPG2KU) ![组图](https://si1.go2yd.com/get-image/16vIeWlQf8D) 
#### 主要 API
#### NativeExpressAd
方法名 | 方法介绍
-- | --
loadAD() | 加载广告，默认返回一条广告
NativeExpressAd(Context context, AdSize adSize, String posID, NativeExpressADListener listener) | 构造方法，广告相关状态会通过NativeExpressADListener通知开发者。参数说明：context、AdSize（当前版本传null）、posId（广告位 ID）、NativeExpressADListener（广告状态监听器）。
setVideoOption(VideoOption option) | （可选方法）指定视频广告的播放配置，配置包含：1. autoPlayPolicy，默认值为1，指定不同网络下的视频播放策略，当前默认为自动播放。2. autoPlayMuted，默认值为ture，指定视频自动播放时是否静音，当前默认为静音播放。3.needCoverImage，默认值为ture，指定视频是否需要封面图，当前默认为需要封面图。
#### NativeExpressADListener
方法名 | 方法介绍
-- | --
onADClicked(NativeExpressAdView nativeExpressAdView) | 广告点击
onADClosed(NativeExpressAdView nativeExpressAdView) | 广告被关闭，将不再显示广告，此时广告对象已经释放资源，不可以再次用来展示了
onADExposure(NativeExpressAdView nativeExpressAdView) | 广告曝光
onADLoaded(List<NativeExpressAdView> nativeExpressAdViews) | 广告数据加载成功，返回了可以用来展示广告的NativeExpressAdView，但是想让广告曝光还需要调用NativeExpressAdView的 render 方法
onNoAD(AdError adError) | 广告加载或展示过程中出错，AdError中包含了错误码和错误描述，具体错误码内容可参考错误码说明
onRenderFail(NativeExpressAdView nativeExpressAdView) | NativeExpressAdView渲染广告失败
onRenderSuccess(NativeExpressAdView nativeExpressAdView) | NativeExpressAdView渲染广告成功
#### NativeExpressAdView

方法名 | 方法介绍
-- | --
render() | 渲染广告
#### 接入注意事项
* 您可以按需进行视频广告播放的个性化配置。
* 横竖屏切换可能造成尺寸问题，结合信息流场景，建议您禁止横竖屏切换，可以在AndroidManifest中加入android:screenOrientation="portrait"
#### 接入代码示例
```
//仅展示关键代码

// 加载广告
public void loadAd(){
    NativeExpressAd nativeExpressAd = new NativeExpressAd(itemView.getContext(), null,"8b528edc477ba63d", this);
 int autoPlayPolicy = 1;
 // 注意：如果您在平台上新建平台模板广告位时，选择了支持视频，那么可以进行个性化设置（可选）
 nativeExpressAd.setVideoOption(new VideoOption.Builder()
            .setAutoPlayPolicy(autoPlayPolicy) // WIFI 环境下可以自动播放视频
 .setAutoPlayMuted(true) // 自动播放时为静音
 .build());
 nativeExpressAd.loadAD();
}

@Override
public void onADLoaded(List<NativeExpressAdView> var1) {
    NativeExpressAdView sdkView = null;
 for (NativeExpressAdView adView : var1) {
        if (adView != null ) {
            sdkView = adView;
 break;
 }
    }
    if (nativeContainer.getChildCount() > 0) {
        nativeContainer.removeAllViews();
 }
    if (sdkView != null){
        sdkView.render();
 sdkView.setMediaListener(this);
 viewMap.put("01", sdkView);
// 需要保证 View 被绘制的时候是可见的，否则将无法产生曝光和收益。
 nativeContainer.addView(sdkView);
 }
}
@Override
public void onRenderFail(NativeExpressAdView var1) {

}

@Override
public void onRenderSuccess(NativeExpressAdView var1) {

}

@Override
public void onADExposure(NativeExpressAdView var1) {
}

@Override
public void onADClicked(NativeExpressAdView var1) {

}
//关闭广告时将view移除
@Override
public void onADClosed(NativeExpressAdView var1) {
     if (var1 != null){
         try{
             ThreadUtils.post2UI(new Runnable() {
                 @Override
 public void run() {
                     nativeContainer.removeView(var1);
 }
             });
 }catch (Exception e){
             e.printStackTrace();
 }
     }
}
@Override
public void onNoAD(AdError adError) {

}
```
#### 错误码
code | 说明
-- | --
1 | 不支持的模版类型
2 | 字段错误
3 | 素材加载失败
504 | 网络错误
2001 | 初始化失败
4001 | 参数错误
5001 | 没有广告填充


