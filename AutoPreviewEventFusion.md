The `AutoPreviewEventFusion.java` OpMode is built on the concept of Sensor Fusion to achieve robust autonomous robot navigation. It primarily uses a Dead Reckoning Odometry system, stabilized by an Inertial Measurement Unit (IMU), and enhanced by AprilTag Vision for high-precision alignment. 
Here are the basic concepts employed in the OpMode: 
1. **Localization** (Sensor Fusion) 
The robot determines its position (_robotX_, _robotY_, _robotHeading_) using a blend of sensor data: 
* **Dead Reckoning Odometry**: This is implemented in the `updateOdometry()` method.
  It calculates the robot's change in position (_deltaX_Field_, _deltaY_Field_) by tracking the change in encoder ticks on the four drive motors. This is the Primary source of linear displacement data. 
  It uses a Mecanum-based approximation to estimate forward/backward (Axial) and sideways (_Lateral_/_Strafe_) movement in the robot's local frame.
* **IMU Stabilization**: The robotHeading is updated directly by reading the Yaw angle from the IMU. 
  The IMU provides a highly reliable, instantaneous, and non-drifting rotation measurement, which is crucial for accurately projecting the local encoder movement onto the Field Frame (the real world). 
* **AprilTag Correction** (Optional Fusion): The `correctPosition()` stub shows how the robot can use an absolute pose derived from a visible AprilTag to instantly correct or "reset" the drift accumulated in the encoder-based robotX and robotY position. This provides a periodic, absolute reference to prevent long-term error. 
2. Navigation and Control 
The OpMode uses a high-level Field-Centric P-Controller to execute movement and path following: 
* **Waypoint Navigation**: The primary movement function is `driveToWaypoint(Waypoint target)`. It takes a target coordinate (x, y, heading) and continuously drives the robot toward it. 
* **Field-Centric Control**: The control loop calculates the position error (dx, dy) and then transforms this desired field movement vector into a robot-relative movement vector (_axial_, _lateral_) using the robot's current IMU-based robotHeading. 
* **P-Controller** (Proportional Control): Movement and turning powers are calculated based on the error multiplied by a proportional gain (P_DRIVE_GAIN, P_TURN_GAIN). The greater the error (_distance_ or _angle_), the faster the robot moves/turns. 
3. Computer Vision 
AprilTags are used for both initial robot path determination and final, precise scoring alignment: 
* **Path Selection** (Obelisk Scan): The `SCAN_OBELISK` state uses the `scanForAprilTag(-1)` to identify a field-side AprilTag (the Obelisk) to determine which scoring zone to target, typically used to detect game element randomization. 
* **Targeted Alignment** (DRIVE_TO_GOAL): This state switches from the odometry-based waypoint movement to AprilTag-Feedback Control. The `AprilTagMovementController` class uses the detected tag's pose (_Range_, _Bearing_, _X-Error_) to directly calculate the drive, strafe, and turn powers needed to approach and align precisely with the goal, ensuring accurate scoring within a small `DISTANCE_TOLERANCE`. 
4. Program Structure 
The autonomous operation is managed by a structured Finite State Machine (FSM): 
* **States**: The RobotState enumeration defines a clean sequence of actions (e.g., `SCAN_OBELISK`, `DRIVE_TO_GOAL`, `LAUNCH`, `LEAVE_LAUNCH_LINE`). 
* **Execution Flow**: The `runAutonomousRoutine()` method contains a main while loop with a switch statement that ensures the robot completes one state's task (like arriving at a waypoint or completing a scan) before transitioning to the next state. 
* **Pre-Match Selection**: The `while (!isStarted() && !isStopRequested())` loop allows the drive team to use Gamepad 1 to select the starting Alliance and Position, customizing the robot's path before the match begins. 
### User Interface Instructions  
This autonomous OpMode, _Preview Event Fusion Auto_, requires the user to select the Alliance Color and the Starting Position on the field before the match begins. 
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