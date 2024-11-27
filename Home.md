# Welcome to the FtcRobotController wiki!

This repository is a fork. As my favorite philosopher, Yogi Berra, said, "When you come to a fork in the road, take the fork."

## Android Debug Bridge    
[Reference](https://developer.android.com/tools/adb)  
* Connect to REV Robotics Control Hub  
* List Attached Devices  
* Install FTC Software  
* Transfer files between REV Robotics Control Hub and Dev Computer  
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
### Transfer files between REV Robotics Control Hub and Dev Computer  
There are two options for this operation - push and pull.  
#### Push  
Push will transfer files from the Dev computer to the Android device:
```
$ adb push _local_ _remote_
```
#### Pull  
Pull will transfer files from the Android device to the Dev computer  
```
$ adb pull _remote_ _local_
```
When performing these commands, substitute the proper values for local and remote. These should be folder or filenames on the respective computers.
#### Example
$ adb pull /sdcard/VisionPortal*.* ~/Downloads
#### A More Productive Method for File Transfer
In Android Studio, drill down from the menu bar: _View_ --> _Tool Windows_ --> _Device Explorer_ --> _Files_ (tab) --> _sdcard_
The files will be listed with the following nomenclature: `VisionPortal-CameraFrameCapture-n.png` where n is a six-digit number starting at 000000 and increasing sequentially. For example, _Vision-CameraFrameCapture-000000.png_ for the first file. You can select all the files you wish to transfer to another location (perhaps on your Dev computer) in a single operation.