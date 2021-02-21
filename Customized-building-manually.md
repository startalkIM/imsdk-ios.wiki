# If you are using x86_64 base Apple Hardware


## Set working path and environment

```
export $STKIOSDIR=/path/to/you/workdir
export $debug=true
```

replace `/path/to/your/workdir` with your build and compile directory.

## Clone Github projects.

We clone the imsdk-ios project first:

```
git clone https://github.com/startalkIM/imsdk-ios.git
```
Then we go into the imsdk-ios directory, clone other related projects:

```
cd imsdk-ios &&
git clone https://github.com/startalkIM/QIMReactNativeLibrary.git &&
git clone https://github.com/startalkIM/libqimuikit-ios.git &&
git clone https://github.com/startalkIM/libqimgeneralmodule-ios.git &&
git clone https://github.com/startalkIM/libqimcommon-ios.git &&
git clone https://github.com/startalkIM/libqimkitvendor-ios.git &&
git clone https://github.com/startalkIM/libqimdatabase-ios.git &&
git clone https://github.com/startalkIM/libqimcommoncategories-ios.git
```
The whole projects clone out are about 541M, if the connectivity of Github is unstable, your clones can't reach to full 541M around of size, you may try to download these from our official website: https://i.startalk.im/home/#/download

## Comment out irrelevant dependency

Edit file 
`$STKIOSDIR/imsdk-ios/libqimuikit-ios/QIMUIKit.podspec` search for  line like `s.dependency 'RTLabel'` and comment it out as: `# s.dependency 'RTLabel'`


## Excute pod install in imsdk-ios

```
cd $STKIOSDIR/imsdk-ios
pod install
```

or use online command:

```
cd $STKIOSDIR/imsdk-ios &&
debug=true pod install
```

be careful to check the $STKIOSDIR is your build directory.

## Copy RTLabel into local build directory

```
cp $STKIOSDIR/imsdk-ios/RTLabel.* $STKIOSDIR/imsdk-ios/libqimuikit-ios/QIMUIKit/QTalkMessageBaloon/
```
If RTLabel.h and RTLabel.m are not found in directory imsdk-ios, get them manually from:  

https://github.com/gtouchgogo/imsdk-ios/blob/master/RTLabel.h  
https://github.com/gtouchgogo/imsdk-ios/blob/master/RTLabel.m  

## Open project in Xcode 

 **File** -> **Open** -> select **IMSDK-iOS.xcworkspace** -> **open**

## Add RTLabel in compile source

> **Build Phases** -> **Compile Sources** ->  **"+"** -> **Add Other** -> select RTLabel.m in $STKIOSDIR/imsdk-ios/RTLabel.m -> **finish**

## Build && Run project in XCode.


# if you are using m1 or other later Apple hardware