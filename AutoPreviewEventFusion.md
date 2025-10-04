### User Interface Instructions 
This autonomous OpMode, "Preview Event Fusion Auto", requires the user to select the Alliance Color and the Starting Position on the field before the match begins. 
### Pre-Match Setup and Selection 
Use Gamepad 1 to make the following selections while the OpMode is initialized and awaiting the **START** command: 

| Selection Category | Gamepad 1 Button | Value Selected | 
|--------------------|------------------|----------------| 
| Alliance Color | X or □ (Left Face Button) | RED Alliance (Initial Default) | 
|  | B or O (Right Face Button) | BLUE Alliance | 
| Starting Position | D-Pad Up | POS1 (Starting Position 1) | 
|  | D-Pad Right | POS2 (Starting Position 2) | 
|  | D-Pad Down | POS3 (Starting Position 3) | 
#### Driver Hub Telemetry Output: 
The Driver Hub will display the current selections under the _Current Selection_ telemetry line. Ensure these match your planned strategy before pressing **START**. 
* **Alliance**: Shows either RED or BLUE. 
* **Position**: Shows either POS1, POS2, or POS3. 
* **Status**: Shows Ready for Selection. 
### Required Presets and Initialization Values 
For the autonomous routine to function correctly, the following constants and initial values must be correctly configured in the Java code based on the specific robot hardware and the current game field setup. 
#### Alliance-Specific & Field Configuration 

| Constant / Variable | Description | Value Needed | 
|---------------------|-------------|--------------| 
| targetAprilTagID | The ID of the field AprilTag associated with the scoring zone for the selected alliance. | RED: RED_GOAL_TAG_ID (24) BLUE: BLUE_GOAL_TAG_ID (20) | 
| redPos1Waypoint / bluePos1Waypoint | Initial Robot Pose (X, Y, Heading) set in runOpMode(). This must correspond to the actual starting location on the field for the chosen alliance/position. | Field coordinate values (inches/degrees) based on FTC field geometry.
imu.resetYaw()	The IMU is reset to align its zero point with the heading of the starting waypoint (e.g., 90° for Red, -90° for Blue). |  Performed automatically in runOpMode(). | 
#### Robot-Specific Calibration 
These constants are critical for accurate dead-reckoning (Odometry) and must be precisely calibrated for the robot's physical characteristics. 

| Constant | Description | Initialization Requirement | 
|----------|-------------|----------------------------| 
| TICKS_PER_MOTOR_REV | The encoder ticks reported for one full motor shaft rotation. | Must match your specific motor/encoder combination (e.g., 537.7 for 20:1 motor). | 
| WHEEL_DIAMETER_INCHES | The physical diameter of the drive wheels. | Must match your wheels (e.g., 4.0 inches). | 
| DRIVE_GEAR_REDUCTION | The ratio of the motor shaft speed to the wheel speed (typically 1.0 for direct drive). | Must match any external gearing between the motor and wheel. | 
| TICKS_PER_INCH | Calculated value used to convert encoder ticks to physical distance. | Derived from the three values above. | 
| CAMERA_OFFSET_X/CAMERA_OFFSET_Y | The physical offset (in inches) of the camera lens relative to the robot's center of rotation. | Must be measured and set for AprilTag targeting accuracy. | 



<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>