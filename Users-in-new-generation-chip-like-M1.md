if you are using Apple m1 hardware, you need to do extra steps below:

*  turn off all Terminal windows you've open
*  exit current running Terminal process
*  go to **Finder**->**Applications**->**Utilities**, find out **Terminal app**, right click, click **Get Info**
*  check the check box of **"Open using Rosetta"**
*  then open a Terminal window
*  run `sudo gem install cocoapods`
*  run `sudo gem install ffi`
*  then go to imsdk-ios directory, run `pod install`