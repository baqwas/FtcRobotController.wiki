# Welcome to the FtcRobotController wiki!

This repository is a fork. As my favorite philosopher, Yogi Berra, said, "When you come to a fork in the road, take the fork."

## Android Debug Bridge    
[Reference](https://developer.android.com/tools/adb)  

### Connect to REV Robotics Control Hub  
The basic method (which comes in handy when the youth team has busted the USB-C connector on the Control Hub - _more common than you think_) is:
```
$ adb connect 192.168.43.1:5555
* daemon not running; starting now at tcp:5037
* daemon started successfully
connected to 192.168.43.1:5555
$ 
```
### List Attached Devices
```
$ adb devices
List of devices attached
192.168.43.1:5555	device

$ 
```
### Install FTC Software
In the event that the REV Hardware client is unsupported on your computer but you still need to upload the FTC software external to Android Studio, you can use adb as shown below to perform the operation:
```
$ adb install path_to_apk
```
An APK file, or Android Package Kit, is a file format used for the distribution and installation of Android apps.  