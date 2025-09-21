### Program Specifications

This `AprilTagOptimizeExposure` `OpMode` is a **teleoperated diagnostic tool** designed to help teams manually tune the **exposure** and **gain** settings of a webcam for optimal AprilTag detection. The core problem this program solves is **motion blur**, which can interfere with vision processing. By allowing a user to find the lowest possible exposure that still provides reliable tag detection, the program helps minimize motion blur and improve the overall robustness of the vision system.

The program's key features include:
* **Manual Camera Control**: It provides a direct interface to adjust the **exposure** (shutter speed) and **gain** (light sensitivity) of the webcam. Since this functionality is not available on a phone's built-in camera, it is strictly for use with external webcams.
* **Optimal Tuning Method**: The recommended process is to start with a very low exposure and high gain. The user then gradually increases the exposure until AprilTags are reliably detected at the desired operational distance.
* **Real-time Feedback**: The `telemetry` on the Driver Station provides real-time updates on the current exposure and gain values, as well as the number of AprilTags currently detected. This feedback is essential for the tuning process.
* **Gamepad Interface**: The program maps exposure and gain adjustments to the gamepad's bumpers and triggers, providing an intuitive way to make fine-tuned changes on the fly.
* **Hardware Requirements**: This `OpMode` requires a **webcam** configured with the name `Webcam1`. It is designed to be used while viewing a live camera preview, which can be done on the Robot Controller's screen or via an external mirroring tool like `scrcpy` or an HDMI monitor.

***

### User Interface Instructions

This `OpMode` is a tuning tool. The user's role is to manually adjust camera settings using a gamepad while observing the results on the Robot Controller's screen.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `AprilTag: Optimize Exposure` `OpMode`.
3.  Ensure your **webcam** is connected to the Robot Controller and properly configured with the name `Webcam1`.
4.  It is recommended that you place an AprilTag on a surface where you can observe it from a distance.
5.  If using a Control Hub, connect it to a monitor via the HDMI port or use a screen mirroring tool like `scrcpy` to see the live camera feed.
6.  Press **INIT** to initialize the webcam. The `telemetry` will display a message indicating it's waiting for the camera to open.
7.  Press **PLAY** to start the program.

#### During Execution
* The program will automatically set the camera to a low exposure and high gain to begin the tuning process.
* The `telemetry` will display the current **Exposure** and **Gain** values, as well as the number of detected AprilTags.
* **Use the gamepad to adjust the settings**:
    * **Left Bumper**: Increase **Exposure**.
    * **Left Trigger**: Decrease **Exposure**.
    * **Right Bumper**: Increase **Gain**.
    * **Right Trigger**: Decrease **Gain**.
* While adjusting the settings, observe the live camera preview on the Robot Controller's screen.
* The goal is to find the lowest `Exposure` value that still allows for reliable detection of the AprilTag from your target distance. If the image is too dark, increase the `Gain` first, and then gradually increase the `Exposure`.
* The `telemetry` will show "none" if no tags are detected, or the number of detected tags. Aim for a value of 1 or more for your target tag.

#### Post-OpMode
* Once you have found the optimal `Exposure` and `Gain` values, note them down. You can then use these values in your other vision programs (e.g., `AprilTagDriveToTag`) to improve performance and reduce motion blur.
* Press the **STOP** button on the Driver Hub to end the program.

<[prev]()> <[home]()>