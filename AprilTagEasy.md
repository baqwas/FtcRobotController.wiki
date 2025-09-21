### Program Specifications

This `AprilTagEasy` `OpMode` is a **teleoperated vision program** designed to detect and report the position of **AprilTags**. It serves as a **basic tool for testing and debugging** a robot's vision system. The program uses the `AprilTagProcessor` to efficiently identify AprilTags and calculate their position relative to the robot's camera. 

The program's core functionality includes:
* **Camera Initialization**: The `OpMode` is configurable to use either a **webcam** or the **phone's built-in camera**. It initializes a `VisionPortal` to manage the camera stream and an `AprilTagProcessor` to handle the detection.
* **AprilTag Detection**: The program continuously scans for AprilTags in the camera's field of view. When one or more tags are detected, it retrieves their data, which includes:
    * **ID and Name**: The unique identifier and human-readable name of the tag.
    * **3D Pose (XYZ)**: The tag's position relative to the camera in three-dimensional space (right, forward, and up).
    * **Rotation (PRY)**: The tag's orientation in pitch, roll, and yaw.
    * **Distance (RBE)**: The range, bearing, and elevation to the tag.
* **Telemetry Reporting**: The program provides a detailed report of all detected AprilTags on the Driver Station's `telemetry`. This data is crucial for a team to verify that their vision system is working correctly and for calibrating the robot's pose.
* **Resource Management**: The program allows the user to stop and resume the camera stream to save CPU resources, which is useful during a match when vision processing might not be needed constantly.

***

### User Interface Instructions

This `OpMode` is a **teleoperated** program that provides real-time feedback on AprilTag detection via the Driver Station. The user's interaction is limited to starting and stopping the program and managing the camera stream.

#### Pre-OpMode
1.  On the **Driver Station**, navigate to the **TeleOp** tab.
2.  Select the `AprilTag: Basic 'n Easy` `OpMode`.
3.  Ensure your **webcam** is connected to the Robot Controller and properly configured, or that you are using the phone's built-in camera as configured in the code.
4.  Press **INIT** to initialize the camera and AprilTag processor. The `telemetry` will display a "Touch START button to proceed" message.
5.  Press **PLAY** to begin the program.

#### During Execution
* The `telemetry` on the Driver Station will continuously update with information about any detected AprilTags.
* If a tag is visible, the `telemetry` will list its **ID**, **name**, **XYZ coordinates**, **rotation**, and **distance** metrics.
* **Gamepad Controls (Gamepad 1):**
    * Press the **DPAD UP** button to **resume** the camera stream if it has been stopped.
    * Press the **DPAD DOWN** button to **stop** the camera stream and save CPU resources. This will also halt any AprilTag detection and telemetry updates until the stream is resumed.
* You can also view the live camera stream on the Driver Station by tapping the **three dots** in the top-right corner and selecting **"Camera Stream"**.

#### Post-OpMode
* To stop the program, press the **STOP** button on the Driver Station. This will also automatically close the camera stream, saving resources.

<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>