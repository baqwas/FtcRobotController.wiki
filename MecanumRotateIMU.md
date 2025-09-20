### Program Specifications

This `MecanumRotateIMU` `OpMode` is a **diagnostic and test program** designed to evaluate the **precision and reliability of a robot's rotation** using an Inertial Measurement Unit (IMU). The `OpMode` is a **TeleOp** program, but it's used as a test bench, not for driver control. It allows a user to initiate precise, pre-defined rotations of the robot by pressing specific buttons on the gamepad. The program uses a `BNO055IMU` to track the robot's absolute heading and a `Datalogger` to record sensor and motor data for later analysis.

The core of the program is the `rotate` method, which takes a target angle and a power level. It uses the IMU to determine the current heading and applies power to the Mecanum wheels to turn the robot until the target angle is reached. The `getAngle` method is crucial, as it processes the IMU's raw Euler angles to provide a continuous, cumulative heading value, correctly handling the +/-180-degree rollovers. The program also logs extensive data, including yaw, pitch, roll, and motor powers, which is invaluable for **tuning the rotation P-gain** and ensuring repeatable performance. 

***

### User Interface Instructions

This `OpMode` is a specialized TeleOp program for testing. It requires a gamepad to initiate commands, but the robot's movements are fully automated once a command is given.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `Mecanum: Rotate IMU` `OpMode`.
3.  Press **INIT** to initialize all hardware.
4.  The `telemetry` will display "_Mode: Calibrating..._" while the IMU performs its self-calibration. Wait for this to complete; it should only take a few seconds. The calibration status will be displayed afterward.
5.  Wait for the match to begin and press **START**. The telemetry will update to "_Mode: running._"

#### During Execution
* The program will now be waiting for user input from **Gamepad 1**. Use the D-pad or a button to trigger a rotation.
* **To rotate the robot to a specific angle, press one of the following buttons:**
    * **X / Square button:** Rotates the robot **45 degrees**.
    * **A / Cross button:** Rotates the robot **90 degrees**.
    * **Y / Triangle button:** Rotates the robot **135 degrees**.
    * **B / Circle button:** Rotates the robot **180 degrees**.
* After each rotation is completed, the robot will stop and the IMU's heading will be reset to zero for the next rotation.
* The `telemetry` will continuously display the **IMU heading**, **global angle**, and any **correction** values.

#### Post-OpMode
* The program will continue to run until the **STOP** button is pressed on the Driver Hub.
* The extensive sensor and power data collected during the run will be saved to a `.csv` file on the Robot Controller's internal storage for later analysis.

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>