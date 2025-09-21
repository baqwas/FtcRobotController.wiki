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

<[prev]()> <[home]()>