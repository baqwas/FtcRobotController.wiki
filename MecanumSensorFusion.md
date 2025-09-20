### Program Specifications

This `MecanumSensorFusion` `OpMode` is a fully **autonomous program** for a robot with a **Mecanum drive train**. It represents an advanced approach to autonomous navigation by combining multiple technologies:
* **Path Planning:** The `MecanumPathPlanner` class uses an A* search algorithm to find an optimal path around a simulated obstacle on a predefined grid.
* **Sensor Fusion:** A **Kalman Filter** is used to fuse data from the robot's **drivetrain encoders** and a **BNO055 IMU**. This sensor fusion provides a highly accurate and robust estimate of the robot's position and heading, as it corrects for errors like wheel slippage and IMU drift. 
* **PID Control:** A **Proportional-Integral-Derivative (PID) controller** is used to precisely navigate the robot along the calculated path. One PID controller manages the robot's positional error, while another controls its heading, ensuring it follows the path accurately and maintains its orientation.

The program initializes all necessary hardware, including the four drive motors and the IMU. It then sets up the Kalman filter with initial state vectors and tunes the process and measurement noise covariances. The program's core loop calculates a path to a target point, and then iteratively drives toward each waypoint on that path, constantly updating its position estimate using the Kalman filter and adjusting its motor power with the PID controllers.

***

### User Interface Instructions

This is an **autonomous** `OpMode`, so there is no user control during the runtime. The user interacts with the program through the `Driver Station` before and after it runs.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **Autonomous** tab.
2.  Select the `Advanced Path Following with Kalman Filter` `OpMode` from the list.
3.  Press **INIT** to initialize all robot hardware. The `telemetry` will display "_Adding simulated obstacle..._" and then "Ready to find path."
4.  Wait for the match to begin and the field to be in an autonomous state.
5.  Press the **START** button to begin the program.

#### During Execution
* The robot will automatically find a path around the simulated obstacle and drive to the target destination.
* You can monitor the robot's progress through the `telemetry` on the Driver Station. The display will show the robot's **current estimated position (X, Y)**, its **heading**, and the **positional and heading errors**.
* No user input is required during this phase.

#### Post-OpMode
* When the robot has successfully reached its destination, the `telemetry` will update to "_Path complete! OpMode finished._"
* The `OpMode` will stop automatically at the end of the autonomous period, or you can press the **STOP** button on the Driver Station at any time to halt the program.

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>