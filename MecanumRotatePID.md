### Program Specifications

This `MecanumRotatePID` `OpMode` is a specialized **TeleOp** program designed as a **test bench** for tuning a robot's rotation using a **PID controller**. It allows a user to trigger precise, repeatable turns by pressing a button on the gamepad. The program uses a **`BNO055IMU`** to track the robot's heading and a **`PIDController`** class to manage the rotation.

The core functionality lies in the `RotatePID` method. Unlike a simple proportional controller, the PID controller uses three terms to calculate motor power:
* **Proportional (P):** Reacts to the current heading error.
* **Integral (I):** Accounts for accumulated error over time, helping to correct for a persistent drift.
* **Derivative (D):** Predicts future error and dampens oscillations, preventing overshooting the target.

This results in a **more accurate and stable rotation**. The program is also configured to log extensive sensor data, PID calculations, and motor powers to a `.csv` file using a `Datalogger` utility. This data is invaluable for fine-tuning the **P, I, and D constants** to achieve optimal performance for a specific robot. 

***

### User Interface Instructions

This is a **TeleOp** `OpMode` used for testing, but it has no free-drive controls. The user initiates specific actions by pressing buttons on a gamepad.

#### Pre-OpMode
1.  On the **Driver Hub**, select the **TeleOp** tab.
2.  Choose the `Mecanum: Rotate PID` `OpMode`.
3.  Press **INIT** to initialize all hardware.
4.  The `telemetry` will display "_Mode: Calibrating..._" while the IMU performs its self-calibration. Wait for this to complete. The calibration status will then be shown.
5.  Wait for the match to begin and press **START**. The telemetry will update to "_Mode: running_".

#### During Execution
* The program will be waiting for your input from **Gamepad 1**.
* To trigger a precise rotation, press one of the following buttons:
    * **X / Square button:** Rotates the robot **45 degrees clockwise**.
    * **A / Cross button:** Rotates the robot **90 degrees clockwise**.
    * **Y / Triangle button:** Rotates the robot **45 degrees counter-clockwise**.
    * **B / Circle button:** Rotates the robot **90 degrees counter-clockwise**.
* The `telemetry` will continuously display the **IMU heading**, **global angle**, and **PID correction** values as the robot turns.
* Once the robot has completed its turn, the `telemetry` will display a "_All done_" message with the target and final power.

#### Post-OpMode
* The program will continue to run and accept new button presses until the **STOP** button on the Driver Hub is pressed.
* All data logged during the run will be saved to a `.csv` file on the Robot Controller for later analysis and PID tuning.

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>