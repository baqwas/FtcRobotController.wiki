### Program Specifications

This `AprilTagLocalization` `OpMode` is a **teleoperated vision program** designed to demonstrate **robot localization** using **AprilTags**. Unlike other vision programs that simply detect a tag's pose relative to the camera, this `OpMode` uses a **calibrated camera pose** to calculate the robot's position and orientation on the competition field. This provides a more advanced and direct method for robot navigation.

The program's core functionality includes:

* **AprilTag-Based Localization**: The program leverages the `AprilTagProcessor` to not only detect tags but also to use them as anchors for **global localization**. The `robotPose` member of each detection provides the robot's estimated position and orientation relative to a known field coordinate system.
* **Camera Calibration**: The program includes a critical step of defining the camera's position and orientation relative to the robot's center. This is done by specifying the `cameraPosition` and `cameraOrientation` variables. These values are essential for the `AprilTagProcessor` to accurately convert the tag's pose (relative to the camera) into the robot's pose (relative to the field).
* **Real-time Telemetry**: The `OpMode` displays real-time `telemetry` on the Driver Station for all visible AprilTags. This telemetry includes the tag's ID, name, and the robot's estimated position (XYZ) and orientation (Pitch, Roll, Yaw) on the field. This information is invaluable for debugging and verifying the accuracy of the localization system.
* **Resource Management**: The program allows the driver to **stop and resume** the camera stream to save CPU resources, which is useful during periods of the match where vision processing isn't needed.

***

### User Interface Instructions

This `OpMode` is a diagnostic tool with limited user interaction. Its purpose is to provide real-time location data on the Driver Hub.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `AprilTag: Localization Test` `OpMode`.
3.  Ensure your **webcam** is connected and properly configured, and that the `cameraPosition` and `cameraOrientation` values in the code are correctly set to reflect your robot's camera placement.
4.  Press **INIT** to initialize the camera and AprilTag processor. The `telemetry` will display a "Touch START to start OpMode" message.
5.  Press **PLAY** to begin the program.

#### During Execution
* The `telemetry` on the Driver Hub will continuously update with localization information as long as AprilTags are in the camera's field of view.
* For each detected AprilTag in the `TagLibrary`, the `telemetry` will display:
    * The tag's **ID** and **Name**.
    * The robot's estimated **position** on the field (X, Y, Z).
    * The robot's estimated **orientation** (Pitch, Roll, Yaw).
* **Gamepad Controls (Gamepad 1)**:
    * Press the **DPAD UP** button to **resume** the camera stream if it has been stopped.
    * Press the **DPAD DOWN** button to **stop** the camera stream. This will save CPU resources but will also halt all localization calculations and telemetry updates.
* You can also view the live camera stream on the Driver Station by tapping the **three dots** in the top-right corner and selecting "Camera Stream." This allows for visual confirmation of tag detection.

#### Post-OpMode
* Press the **STOP** button on the Driver Hub to end the program. The `VisionPortal` will automatically close, saving resources.

# Core Calculations 
The key to this calculation lies within the FTC SDK's `AprilTagProcessor`, which uses the principle of **Perspective-n-Point** (PnP) **problem solving** to perform the coordinate transformation. The process works by linking three critical coordinate frames:
* **Tag Frame** (T): The local coordinate frame of the detected AprilTag. 
* **Camera Frame** (C): The coordinate frame of the robot's camera. 
* **Field Frame** (F): The global coordinate frame of the competition field (usually fixed at a corner). 
## Pnp and Pose Estimation 
The vision processor solves the PnP problem to get the pose (position and orientation) of the Tag relative to the Camera. This results in the transformation matrix T<sub>C←T</sub>​. 
* **Output**: The FTC SDK gives you this result as `AprilTagDetection.ftcPose`, which is the position of the Tag as seen by the Camera (where x is right, y is forward, z is up from the camera). 
## Robot Localization (Camera Position in Field Frame) 
Robot Localization (Camera Position in Field Frame)
To find the robot's (or camera's) position P<sub>C</sub>​ in the Field Frame, the following transformation must occur: 

P<sub>Field</sub>​=T<sub>F←T</sub>​⋅T<sub>T←C</sub> ​

The steps are: 
* Known Tag Position (T<sub>F←T</sub>​): This is the fixed, known location of the AprilTag on the field (e.g., the coordinates for ID 20 or 24). This is defined by the user (typically in a static `AprilTagProcessor.TagLibrary`). 
* Camera Pose (T<sub>T←C</sub>​): The pose of the Camera as seen from the Tag. This is the **inverse** of the vision output.

The primary calculation is: 
P<sub>Camera_in_Field</sub>​=T<sub>F←T</sub>​⋅(T<sub>C←T</sub>​)<sup>−1</sup>

The result, P<sub>Camera_in_Field</sub>​, gives you the (X,Y,Z) coordinates and (_Pitch_, _Roll_, _Yaw_) orientation of the camera relative to the field origin. 
### Robot Position (Robot Position in Field Frame) 
The final step is to translate the camera position to the robot center (or drive base center), which is constant. 
P<sub>Robot_in_Field</sub>​=P<sub>Camera_in_Field</sub>​⋅(T<sub>Camera_in_Robot​</sub>) 
* T<sub>Camera_in_Robot</sub>​ is the **fixed**, **known offset** of the camera relative to the robot's center, which the team defines during initialization. 
### Calculations Assumptions 
The accuracy of the robot's field coordinates hinges on several critical assumptions: 
* **Accurate Tag Library**: The Field Frame coordinates (**T**<sub>F←T</sub>​) for AprilTags 20 and 24 must be _perfectly known_ and defined in the `TagLibrary`. 
* **Accurate Camera Calibration**: The camera's **intrinsic parameters** (focal length, lens distortion coefficients) must be correctly calibrated. This is handled by the `AprilTagProcessor` using a calibration file, but bad calibration leads to large position errors. 
* **Accurate Camera-to-Robot Offset**: The physical offset (**T**<sub>Camera_in_Robot</sub>​) between the camera lens center and the robot's true center of rotation must be measured and defined precisely (in inches/mm). 
* **Rigid Mounting**: The camera must be rigidly mounted to the robot. Any flex or movement causes immediate errors in the reported pose. 
* **Tag Planarity**: The AprilTags themselves are assumed to be perfectly flat and orthogonal to the field's coordinate axes (e.g., perpendicular to the floor/wall). 

```
The following code is from the OpMode: 
telemetry.addLine(String.format(Locale.US,"XYZ %6.1f %6.1f %6.1f  (inch)",
    detection.robotPose.getPosition().x,
    detection.robotPose.getPosition().y,
    detection.robotPose.getPosition().z));
// ...
telemetry.addLine(String.format(Locale.US,"PRY %6.1f %6.1f %6.1f  (deg)",
    detection.robotPose.getOrientation().getPitch(AngleUnit.DEGREES),
    detection.robotPose.getOrientation().getRoll(AngleUnit.DEGREES),
    detection.robotPose.getOrientation().getYaw(AngleUnit.DEGREES)));
```

The key here is `detection.robotPose`. This object is the result of the entire multi-step transformation process implemented internally by the FTC SDK: it represents the Position and Orientation of the Robot Center (after accounting for camera offset) in the Field Coordinate Frame. 
The OpMode retrieves the result of the coordinate transformation performed internally by the SDK package `AprilTagProcessor`.

<[prev]()> <[home]()>