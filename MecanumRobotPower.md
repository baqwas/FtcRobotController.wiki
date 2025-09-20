### Program Specifications

This `MecanumRobotPower` `OpMode` is a **diagnostic and test program** for a robot with a **Mecanum wheel drive train**. The `OpMode` is designed to systematically test the robot's drive motors by applying a specific power level for varying durations and recording the results. It includes an `IMU` to confirm the robot's heading remains stable during the power application.

The program initializes all four drivetrain motors and sets their zero-power behavior to `BRAKE` to ensure they stop instantly. It also uses a `BNO055IMU` for heading stability. The core of the program is a loop that repeatedly calls the `robotPower` method, which applies a constant power of 0.3 to all four motors for a set duration, then stops them. This duration progressively increases from 250 milliseconds to 2000 milliseconds. This methodical test allows a team to evaluate the **consistency and response time of their drivetrain** and to check for motor and encoder health. The `OpMode` also logs data to the `Driver Station` telemetry, showing the current test delay.

***

### User Interface Instructions

This is a **TeleOp** `OpMode`, but it is intended for testing purposes and does not require a gamepad for control. It runs on its own after the user initiates it.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `Mecanum: Robot Power` `OpMode` from the list.
3.  Press **INIT** to initialize the hardware.
4.  The `telemetry` will display "Mode: Calibrating..." while the IMU sensor is calibrating. Wait for this to complete. The calibration status will be displayed afterward. 
5.  Wait for the match to begin and the field to be in an autonomous or TeleOp state.
6.  Press the **START** button to begin the program.

#### During Execution
* The robot will apply power to the motors and then stop them, with the duration of the power application increasing in a timed sequence.
* The `telemetry` on the Driver Hub will display "Mode: running" and the current power application delay (e.g., "Delay: 250", "Delay: 500", etc.).
* No user input is required during the execution.

#### Post-OpMode
* The program will run indefinitely until the user presses the **STOP** button on the Driver Hub.

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>