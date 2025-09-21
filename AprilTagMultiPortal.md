### Program Specifications

The `AprilTagMultiPortal` `OpMode` is a **diagnostic program** designed to demonstrate the use of **multiple cameras and vision processors simultaneously**. It is specifically configured to handle two separate webcams, each with its own `AprilTagProcessor`. The program's primary function is to initialize and run these two camera streams in parallel, allowing a team to verify that their hardware and software setup can support a multi-camera vision system.

Key features of this program include:
* **Multi-Camera Support**: The program uses `VisionPortal.makeMultiPortalView` to configure the Driver Station to display **two separate live camera streams** in a **vertical layout**. This is crucial for debugging and visualizing what each camera sees in real time.
* **Parallel Processing**: It initializes two distinct `AprilTagProcessor` instances, one for each `VisionPortal`. This allows both cameras to continuously detect AprilTags independently.
* **Real-time Telemetry**: The program's main loop provides basic, real-time telemetry on the Driver Station, reporting the number of AprilTags detected by **each individual camera**. This confirms that both vision pipelines are active and working.
* **Hardware Requirements**: This `OpMode` requires a robot with **two separate webcams**, named "Webcam1" and "Webcam2" in the hardware configuration.

***

### User Interface Instructions

This `OpMode` is a specialized diagnostic tool with minimal user interaction. Its main purpose is to display a multi-camera view and confirm simultaneous AprilTag detection.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `AprilTag: Multiple Cameras` `OpMode`.
3.  Ensure your robot is configured with **two webcams**, named `Webcam1` and `Webcam2`, and that they are connected to the Robot Controller.
4.  Press **INIT** to initialize both cameras and their respective vision processors. The `telemetry` will display a "Touch START button to proceed" message.
5.  Wait for the program to fully initialize, then press **PLAY** to begin.

#### During Execution
* The Driver Hub will display **two live camera streams**, one above the other.
* The `telemetry` will continuously update, showing the **number of AprilTags detected by each camera** in real time.
* You can verify the camera feeds by checking what each camera is pointing at. When an AprilTag enters a camera's field of view, the corresponding telemetry count will increase.
* There are **no manual driving controls** in this `OpMode`. Its sole function is to run the vision system.
* You can confirm that both cameras are working correctly by observing the **split screen display** and the corresponding telemetry.

#### Post-OpMode
* Press the **STOP** button on the Driver Hub to end the program.

<[prev]()> <[home]()>