This section has been classified into some basic categories for a quicker drill-down into the functionality of the corresponding features.

For example, with the support of more than one vision camera, a Concept OpMode on Localization, _ConceptAprilTagLocalization_, was introduced in the _external samples_ folder under `/FtcRobotController/main/java/org/firstinspires/ftc/robotcontroller/external/samples/`. Having a good understanding of detection of two AprilTags during a match will enable the robot to know its pose on the field. 
## Pose  
This data can help a team to automate the movement of the robot to precise locations quickly and accurately for pick or place operations.
### Position 
* X, Y, Z coordinates:  
  These represent the 3D position of the AprilTag's center point in relation to the camera's lens center.  
* Units:  
  The units for these coordinates depend on the camera's field of view and calibration.  
### Orientation  
* Pitch, Roll, Yaw:  
  These angles represent the rotation of the AprilTag around the X, Y, and Z axes, respectively.  
* Reference Frame:  
  The orientation is measured relative to the camera's reference frame.  
By accurately determining the pose of an AprilTag, robots can:  
* Navigate:  
  Drive towards or away from the tag, or align themselves with it.   
* Interact:  
  Perform actions like picking up objects or activating mechanisms based on the tag's position and orientation.  
* Calibrate:  
  Use the tag as a reference point to calibrate the robot's sensors and positioning.  

Understanding and leveraging AprilTag pose data is very important in building robots that can rely on autonomous movements.

## Grouping  
The ad-hoc classification of the OpModes in the TeamCode folders are:  
* AprilTag
  * [AprilTagDriveToTag](https://github.com/baqwas/FtcRobotController/wiki/AprilTagDriveToTag)
  * [AprilTagDriveToTagOffset]()
  * [AprilTagEasy](https://github.com/baqwas/FtcRobotController/wiki/AprilTagEasy) 
  * [AprilTagLocalization]()
  * [AprilTagMultiPortal]()
  * [AprilTagOptimizeExposure]()
  * [HelloAprilTag](https://github.com/baqwas/FtcRobotController/wiki/HelloAprilTag)
  * [UtilityCameraFrameCapture]()
* HuskyLens
  * HelloHuskyLens
* OpenCV
  * DetectFaceTest

<[prev]()> <[home]()>