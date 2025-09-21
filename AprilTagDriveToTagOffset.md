This `AprilTagDriveToTag` OpMode is a **teleoperated program** for a **Holonomic (Mecanum or X-Drive)** robot that provides a hybrid control scheme. It allows a driver to manually control the robot while also offering an automated "drive to target" mode that uses **AprilTag** data for precise navigation. The program uses a **proportional control** loop to align the robot with a target tag's position, heading, and distance.

***

### Program Specifications

* **Primary Objective**: To demonstrate a hybrid teleoperated control mode that combines manual joystick input with vision-based, automated navigation to an AprilTag.
* **Targeting Logic**: The robot will attempt to locate a specific AprilTag by its ID (`DESIRED_TAG_ID`). If this value is -1, it will target the first tag it detects.
* **Automated Control**: When the driver enables the automated mode, the program calculates three errors based on the AprilTag's pose data:
    * **Range Error**: The difference between the robot's current distance to the tag and a `DESIRED_DISTANCE`. This error drives the robot forward or backward.
    * **Heading Error**: The tag's bearing, which indicates how much the robot needs to turn to face the tag directly. This error controls the robot's rotation.
    * **Yaw Error**: The tag's yaw, which indicates how much the robot needs to strafe to be centered directly in front of the tag. This error controls the robot's strafing motion.
* **Control Loop**: The program uses **proportional gain** (`SPEED_GAIN`, `STRAFE_GAIN`, `TURN_GAIN`) to convert these errors into motor power commands. These gains can be tuned to adjust the responsiveness and stability of the automated movement. The motor powers are then clipped to a maximum value to prevent overly aggressive movements.
* **Resource Management**: The program includes functions to manually set the camera's **exposure** and **gain**. This is a critical feature that helps reduce motion blur, ensuring more reliable AprilTag detection while the robot is in motion.
* **Hardware**: The program requires a holonomic drivetrain with four motors (`frontLeftDrive`, `frontRightDrive`, `backLeftDrive`, `backRightDrive`) and a camera (webcam or built-in phone camera).

***

### User Interface Instructions

This `OpMode` uses a gamepad for all its functions. The user can switch between a manual driving mode and an automated "drive to target" mode.

#### Pre-OpMode
1.  On the **Driver Station**, select the `Drive To AprilTag` `OpMode` from the TeleOp menu.
2.  Ensure your robot is configured with the correct motor and camera names.
3.  Press **INIT** on the Driver Station.
4.  The `telemetry` will display a message to "Touch START to start OpMode." Wait for this message to appear.
5.  Press **PLAY** to begin.

#### During Execution
* The program starts in **manual control mode**. The `telemetry` will indicate this and provide a prompt to "Drive using joysticks to find valid target."
* **Manual Drive Controls (Gamepad 1)**:
    * Use the **left joystick** to control **forward/backward** and **strafing** movements.
    * Use the **right joystick** to control **turning**.
* **AprilTag Detection**: When the camera detects an AprilTag, the `telemetry` will update to show that a tag has been "Found" and will display its **ID**, **range**, **bearing**, and **yaw**.
* **Automated "Drive to Target" Mode**:
    * **Press and hold the Left Bumper** on Gamepad 1 to activate the automated drive. The `telemetry` will prompt you to do this.
    * The robot will automatically drive, strafe, and turn to approach the detected tag until it reaches the `DESIRED_DISTANCE`.
    * **Release the Left Bumper** at any time to regain manual control.
* **Live Camera View**: You can view the camera stream on the Driver Station by tapping the three dots in the top-right corner and selecting "Camera Stream" to visually confirm tag detection.

#### Post-OpMode
* Press the **STOP** button on the Driver Station to end the program.

<[prev]()> <[home]()>