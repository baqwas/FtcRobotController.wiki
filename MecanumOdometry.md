### Program Specifications

This `MecanumOdometry` `OpMode` is an **autonomous program** designed to navigate a robot with a **Mecanum wheel drive train**. It uses a **holonomic odometry** system for precise localization. Unlike standard drive-by-encoder programs, this one uses three dedicated, unpowered `DcMotorEx` encoders (two for forward/backward movement and one for strafing) to track the robot's position on the field. This method is generally more accurate than using the drivetrain's motor encoders, as it's not affected by wheel slippage.

The program is pre-programmed with a specific path consisting of a sequence of target **(x, y) coordinates** and a **heading**. The `goToPosition` method continuously calculates the robot's current position and heading using the odometry data. It then applies a **proportional control loop** to determine the necessary forward, strafe, and turn powers to guide the robot to the target with high accuracy. This closed-loop feedback ensures the robot corrects its course in real-time until it is within a defined tolerance of its target. 

***

### User Interface Instructions

This is an **autonomous** `OpMode`, so there is no user control during its execution. The user interacts with the program through the `Driver Station` before and after it runs.

#### Pre-OpMode
1.  On the **Driver Station**, navigate to the **Autonomous** tab.
2.  Select the `Mecanum Odometry` `OpMode` from the list.
3.  Press the **INIT** button to initialize the robot's hardware.
4.  Confirm the `telemetry` on the Driver Station shows "Hardware Initialized. Waiting for start."
5.  When the match begins, press the **START** button to begin the program's execution.

#### During Execution
* The robot will execute its pre-defined path autonomously.
* You can monitor the robot's progress by observing the `telemetry` on the Driver Station, which will continuously display the robot's **current position (X, Y)** and **heading** along with the **target position** for the current stage of the path.
* Since this is an autonomous program, the user does not provide any input during this phase.

#### Post-OpMode
* Once the robot has completed all stages of its path, the `telemetry` will update to "Path complete! OpMode finished."
* The `OpMode` will stop automatically at the end of the autonomous period, or you can press the **STOP** button on the Driver Station at any time to halt the program.

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>