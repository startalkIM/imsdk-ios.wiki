#### No visible @interface for 'AFHTTPSessionManager' declares the selector 'GET:parameters:progress:success:failure:'
> AFHTTP after 4.0 adds extra param headers so fix line 115 and line 248  
~~[manager GET:url parameters:params progress:nil~~   
[manager GET:url parameters:params **headers:nil** progress:nil  

#### 'RTLabel.h' file not found
> The old RTLabel repo registered in CocoaPods has deprecated, so we have to add it manually.
> + Download these two files:  
> https://github.com/gtouchgogo/imsdk-ios/blob/master/RTLabel.h  
>https://github.com/gtouchgogo/imsdk-ios/blob/master/RTLabel.m  
> + Add RTLabel.h and RTLabel.m in *imsdk-ios/libqimuikit-ios/QIMUIKit/QTalkMessageBaloon/* or *imsdk-ios/Pods/QIMUIKit/QIMUIKit/QTalkMessageBaloon/*

#### Building for iOS Simulator, but linking in object file built for iOS, file 'Pods/AlipaySDK-iOS/AlipaySDK.framework/AlipaySDK' for architecture arm64
> Set **Exclude architecture arm64** in **build setting**

#### Signing for "IMSDK-iOS" requires a development team. Select a development team in the Signing & Capabilities editor.
> Login your Apple Developer Account in **Xcode** -> **Preference** -> **Accounts** -> **+** -> select your profile in right bar.  
> In **Signing & Capabilities** , choose your team you just added and name a bundle according to it.
