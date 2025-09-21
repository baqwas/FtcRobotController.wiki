### Program Specifications

This `AprilTagDriveToTag` `OpMode` is a **teleoperated program** designed for a **Holonomic (Mecanum or X-Drive)** robot. Its core function is to provide a **hybrid control scheme** that allows a driver to manually operate the robot while also providing an automated "drive to target" mode. The program uses the `AprilTagProcessor` to detect AprilTags and calculate the robot's pose relative to a chosen target. It then uses this visual data to automatically correct the robot's position and heading, driving it to a desired distance from the tag.

The program's key features include:

* **AprilTag Detection & Pose Estimation**: It uses a camera to detect AprilTags and determines their range, bearing, and yaw relative to the camera. This information is used as feedback for the automated control loop.
* **Manual Control**: The program defaults to a standard holonomic teleop mode, where the driver uses joysticks to control forward/backward, strafing, and turning movements. The control rates are reduced to make the robot more precise and controllable.
* **Automated "Drive to Target" Mode**: By pressing and holding the **Left Bumper** on the gamepad, the driver can engage a PID-like control system. This system automatically adjusts the robot's movement to achieve three goals simultaneously:
    1.  **Reduce Range Error**: Drive forward/backward to maintain a `DESIRED_DISTANCE` from the tag.
    2.  **Reduce Bearing Error**: Turn the robot to keep the tag centered in the camera's view.
    3.  **Reduce Yaw Error**: Strafe to align the robot's centerline directly in front of the tag.
* **Camera Control**: The program includes a method to manually set the camera's **exposure** and **gain** to reduce motion blur, which is crucial for reliable AprilTag detection while the robot is moving.
* **Configurable Parameters**: The program's behavior can be customized by adjusting several constants at the top of the code, including `DESIRED_DISTANCE` and the control `GAIN` values for speed, strafe, and turn. This allows for fine-tuning the robot's performance.

***

### User Interface Instructions

This is a **TeleOp** program with a dual control mode. The user interacts with the program using a gamepad to manually drive the robot and a specific button to activate the automated vision-based navigation.

#### Pre-OpMode
1.  On the **Driver Station**, navigate to the **TeleOp** tab.
2.  Select the `Drive To AprilTag` `OpMode`.
3.  Ensure your **webcam** is connected to the Robot Controller and properly configured, or that you are using the phone's built-in camera as configured in the code.
4.  Press **INIT** to initialize all robot hardware and the camera. The `telemetry` will display a message to "Touch START to start OpMode."
5.  Press **PLAY** to begin the program.

#### During Execution
* The program will start in **manual control mode**. The `telemetry` will display a message telling you to "Drive using joysticks to find a valid target."
* **Manual Drive:**
    * Use the **left joystick** to control **forward/backward** and **strafing** movements.
    * Use the **right joystick** to control **turning**.
* **AprilTag Detection**: When a valid AprilTag comes into the camera's view, the `telemetry` will report that the tag has been "Found" along with its **ID**, **range**, **bearing**, and **yaw**.
* **Automated "Drive to Target"**:
    * To engage the automated mode, **press and hold the Left Bumper** on **Gamepad 1**.
    * While the Left Bumper is held, the robot will automatically attempt to drive to the target AprilTag.
    * Releasing the Left Bumper will immediately return control to the manual drive mode.
* **Camera Stream**: You can view the live camera stream on the Driver Station by tapping the **three dots** in the top-right corner and selecting "Camera Stream." This is useful for visually confirming that the robot is tracking the correct tag.

#### Post-OpMode
* To stop the program, press the **STOP** button on the Driver Station. This will also automatically close the camera stream, saving resources.

<[prev]()> <[home]()>