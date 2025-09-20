## Program Specifications 
This **MecanumKalman** OpMode is a fully autonomous program designed for a robot with a Mecanum wheel drive train and holonomic odometry. The program uses three separate unpowered odometry wheels and a BNO055 IMU to track the robot's position and orientation on the field. The core of the program is its navigation system, which employs a Kalman filter (implied by the **OdometryKalman** class name) to fuse data from the odometry encoders and the IMU, providing a more robust and accurate estimate of the robot's position than encoders or IMU alone. 
The program's main function is to execute a predefined path. It does this by iterating through an array of **Waypoint** objects, each with a target (x, y) coordinate and a target heading. The **goToPosition** method continuously calculates the robot's position error relative to the current waypoint and uses proportional control to adjust the forward, strafe, and turn powers to the motors. This closed-loop feedback ensures the robot accurately navigates to each point and maintains the correct orientation. 
## User Interface Instructions 
This is an autonomous OpMode, so there is no user control during the runtime. The user interface is limited to the Driver Hub before and after the program's execution. 
### Pre-OpMode 
* On the Driver Hub, navigate to the Autonomous tab. 
* Select the Mecanum Kalman OpMode from the list. 
* Press INIT to initialize the robot's hardware. 
* Verify the telemetry on the Driver Hub, which should display "Hardware Initialized. Waiting for start."
* Wait for the match to begin and the field to be in an autonomous state. 
* Press the START button to begin the program. 
### During Execution 
* The robot will automatically follow a predefined path. 
You can monitor the robot's progress through the telemetry display, which shows the current position (X, Y) and heading, along with the target position for the current waypoint. 
### Post-OpMode 
When the robot has successfully reached all waypoints in the path, the telemetry will update to "Path complete! OpMode finished." 
The OpMode will stop automatically at the end of the autonomous period, or you can press the STOP button on the Driver Station at any time to halt the program. 

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>