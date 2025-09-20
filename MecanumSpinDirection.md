### Program Specifications

This `MecanumSpinDirection` `OpMode` is a **diagnostic and test program** for a robot with a **Mecanum wheel drive train**. Its primary purpose is to allow a team to verify the correct directional setup of each individual motor. It uses a `BNO055IMU` to confirm that the robot's heading remains stable during forward and backward movements. The `OpMode` also includes a data logger to record sensor and motor data for later analysis.

The program's main function is a series of controlled tests. First, it attempts to calibrate the IMU. Then, it sequentially tests each of the four drivetrain motors. For each motor, it applies a positive power to check for **forward spin** and a negative power to check for **reverse spin**, pausing for 5 seconds between each action. This simple, step-by-step process is crucial for troubleshooting drivetrain wiring and configuration issues. Although the code contains methods for `LinearTravel` and `rotate`, these are not called in the main execution path. This suggests that the primary purpose of this `OpMode` is the initial motor direction check.

***

### User Interface Instructions

This `OpMode` is a specialized **TeleOp** program designed for testing and does not require a gamepad for control during its main test sequence. The user's interaction is limited to the `Driver Station` before and after the program's execution.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `Mecanum: Spin Direction` `OpMode` from the list.
3.  Press **INIT** to initialize the hardware.
4.  The `telemetry` will display "_Mode: Calibrating..._" while the IMU calibrates. This process typically takes a few seconds. The `telemetry` will then update to show the calibration status.
5.  Wait for the match to begin and the field to be in an autonomous or TeleOp state.
6.  Press the **START** button to begin the program.

#### During Execution
* The program will automatically begin its test sequence.
* It will spin each of the four motors individually, first in the forward direction and then in the reverse direction, pausing briefly between each spin.
* The `telemetry` will display the name of the motor currently being tested (e.g., "leftFront", "leftBack", "rightFront", "rightBack") and its spin direction ("forward" or "reverse").
* After testing all four motors, the `telemetry` will display "_Motor: spin test complete_" and the program will pause for 60 seconds before ending.
* No user input is required during the execution.

#### Post-OpMode
* The program will stop after a 60-second delay or when you press the **STOP** button on the Driver Hub.
* Any data logged during the run will be saved to a `.csv` file on the Robot Controller.

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>