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

## install Pod

run the command below in the Terminal command line:

```
sudo gem install cocoapods
```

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

## Login your apple id and input your developer certificate

If you want to fully build and bundle the final package, you need to setup the development certificates, the procedure is:

1. Start Xcode -> Perferences -> Account -> + an account you applied for issuing package to App Store
2. Back to IMSDK-iOS workspace, Choose TARGETS-> IMSDK-iOS, then select Signing & Capabilities, Choose the account above to Team field, if you are using a enterprise developer account, it'll shows a company or your organization name.

## Add RTLabel in compile source

> **Build Phases** -> **Compile Sources** ->  **"+"** -> **Add Other** -> select RTLabel.m in $STKIOSDIR/imsdk-ios/RTLabel.m -> **finish**

## Build && Run project in XCode.


# if you are using m1 or other later Apple hardware

Recently Apple newly launched M1 chip based Mac hardware, it's in fact arm64 arch with some GPU support, with pretty good performance and relatively fair costs, many users began to migrate to M1 based hardware, and that brings a lot new problems we need to address. Here are some more steps if you are using M1 based Apple hardware.

## Change Terminal setting to use intel arch

Because many Pod dynamic library still using x86_64 based code, so we need to tell Pod to rung under Rosetta emulator, thus let x86_64 based Pod relate command and dynamic link libraries could be run without problem, set as follows:

1, Exit all your Terminal shell
2, Go to Finder -> Applications -> Utilities
3, Right click Terminal program -> Get Info -> check the check box besides "Open using Rosetta"
4, Close Get Info dialog
5, Relaunch Terminal program

## install Pod

run the command below in the Terminal command line opened above

```
sudo gem install cocoapods
```

## install ffi for Pod/ruby

run command below to install ffi (dynamic link libraries framework) support to Pod, only M1 hardware need it, this is for x86_64 dlls running under Rosetta in M1 hardware.

```
sudo gem install ffi  
```

## update pod repo with https URL

Pod update normally user your git account setting directly, i.e. use git@github.com/xxx as url to access git, that means you need to setup your git access first, if you've done it and programming with github.com freely in your Mac, you may omit this step, but if you are fresh user  under mac and github, you need to replace git@github.com url with a https one, like below:

```
pod repo add cocoapods https://github.com/CocoaPods/Specs.git
```

## Do a pod repo update

```
pod repo update
```

## Clone all the source code

Same as above:

```
cd $STKIOSDIR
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
## pod install

To calculate the dependencies of IMSDK-iOS, execute command:

```debug=true pod install```

the expected output is:

```
...
Downloading dependencies
Generating Pods project
Adding app icons for Pods-IMSDK-iOS
Integrating client project
Pod installation complete! There are 7 dependencies from the Podfile and 48 total pods installed.

[!] Your project does not explicitly specify the CocoaPods master specs repo. Since CDN is now used as the default, you may safely remove it from your repos directory via `pod repo remove master`. To suppress this warning please add `warn_for_unused_master_specs_repo => false` to your Podfile.
```

## Some extra build setting for emulator run in arm64

Due to many dynamic libraries (especially Alipay-framework) still compiled under x86_64 arch, if you need to run emulator in XCode for Apple M1 hardware, some extra configure needed to set:

1. set ``Build Active Architecture Only`` in ``Build Setting`` to ``No`` for both IMSDK-iOS project and Pods project
2. set ``Excluded Architectures`` to ``arm64`` for IMSDK-iOS project

## ios emulator 13.7+ problem

Current emulator version > 13.7 will not run under M1 + Xcode combo, still don't know why, may be Apple's bug, you need to downgrade or download 13.7 emulator to do the emulate development.