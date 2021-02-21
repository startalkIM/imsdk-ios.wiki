
+ Set working path and env
```
echo $STKIOSDIR=/path/to/you/workdir
echo $debug=true
```

+ Clone Github projects.
```
git clone https://github.com/startalkIM/imsdk-ios.git &&
cd imsdk-ios &&
git clone https://github.com/startalkIM/QIMReactNativeLibrary.git &&
git clone https://github.com/startalkIM/libqimuikit-ios.git &&
git clone https://github.com/startalkIM/libqimgeneralmodule-ios.git &&
git clone https://github.com/startalkIM/libqimcommon-ios.git &&
git clone https://github.com/startalkIM/libqimkitvendor-ios.git &&
git clone https://github.com/startalkIM/libqimdatabase-ios.git &&
git clone https://github.com/startalkIM/libqimcommoncategories-ios.git
```
> If connectivity through Github is unstable, you can download these from our official website: https://i.startalk.im/home/#/download

+ Comment unrelevant dependency
```
vim $STKIOSDIR/imsdk-ios/libqimuikit-ios/QIMUIKit.podspec +247
# s.dependency 'RTLabel'
```

+ Excute pod install in imsdk-ios
```
cd $STKIOSDIR/imsdk-ios
pod install
```

+ Copy RTLabel into local
```
cp $STKIOSDIR/imsdk-ios/RTLabel.* $STKIOSDIR/imsdk-ios/libqimuikit-ios/QIMUIKit/QTalkMessageBaloon/
```
> If RTLabel.h and RTLabel.m are not found in directory imsdk-ios, plz get these mannualy from:  
https://github.com/gtouchgogo/imsdk-ios/blob/master/RTLabel.h  
https://github.com/gtouchgogo/imsdk-ios/blob/master/RTLabel.m  

+ Open project in Xcode 
> **File** -> **Open** -> select **IMSDK-iOS.xcworkspace** -> **open**

+ Add RTLabel in compile source

> **Build Phases** -> **Compile Sources** ->  **"+"** -> **Add Other** -> select RTLabel.m in $STKIOSDIR/imsdk-ios/RTLabel.m -> **finish**

+ Build && Run project in XCode.