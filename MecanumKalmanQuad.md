## Program Specifications 
This **MecanumKalmanQuad** OpMode is an autonomous program designed to navigate a Mecanum wheel drive train using a sophisticated odometry system. Unlike traditional odometry that uses separate, unpowered wheels, this program leverages the built-in encoders on all four drivetrain motors for localization. This approach simplifies the robot's mechanical design by eliminating the need for dedicated odometry wheels.  
 The class uses a BNO055IMU (Inertial Measurement Unit) to track the robot's heading and combines this data with the wheel encoder readings using a Kalman filter. The Kalman filter is an algorithm that fuses data from multiple sensors to produce a more accurate and reliable position estimate. This is crucial for autonomous navigation, as it helps to correct for wheel slippage and other measurement errors. 

The OpMode is pre-programmed with a series of Waypoint objects, each defining a target (x, y) coordinate and heading. The **goToPosition** method implements a proportional control loop to continuously adjust the robot's motor powers, guiding it to each waypoint while maintaining the correct orientation. The loop continues until the robot is within a specified tolerance of its target position and heading, at which point it proceeds to the next waypoint. 
## User Interface Instructions 
This is an autonomous OpMode, so there is no user control during the runtime. The user interface is limited to the Driver Station and RC Phone before and after the program's execution. 
### Pre-OpMode 
* On the Driver Station, navigate to the Autonomous tab. 
* Select the Mecanum Kalman Quad OpMode from the list. 
* Press INIT to initialize the robot's hardware. 
* Verify the telemetry on the Driver Station, which should display "_Hardware Initialized. Waiting for start._" 
* Wait for the match to begin and the field to be in an autonomous state. 
* Press the START button to begin the program. 
### During Execution 
The robot will automatically follow a predefined path. 
You can monitor the robot's progress through the telemetry display, which shows the current position (X, Y) and heading, along with the target position for the current waypoint. 
Since this is an autonomous program, the user does not provide any input during the execution phase. 
### Post-OpMode 
When the robot has successfully reached all waypoints in the path, the telemetry will update to "Path complete! OpMode finished." 
The OpMode will stop automatically at the end of the autonomous period, or you can press the STOP button on the Driver Station at any time to halt the program. 

### Waypoint example 
```
Waypoint[] path = {
                    new Waypoint(0, 24, 0),
                    new Waypoint(24, 24, 90),
                    new Waypoint(24, 48, 0)
}; 
```

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>