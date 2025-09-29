## Program Overview 
This OpMode provides an autonomous routine for a robot equipped with a Mecanum drive, an IMU, and a vision system using a webcam. The robot's navigation is driven by AprilTag detection, allowing it to autonomously find specific tags (the Obelisk and an Alliance-specific Goal) and navigate to a waypoint relative to them. 
The program is structured as a Finite State Machine (FSM) to manage its behavior and progression through the autonomous sequence. It uses a Proportional (P) control loop for precise movement and heading correction. 
## Hardware Requirements 
This program requires the following hardware components, configured with the specified names in the robot's hardware configuration file: 
* Motors:
  * motorLeftFront (DcMotorEx)
  * motorLeftBack (DcMotorEx)
  * motorRightFront (DcMotorEx)
  * motorRightBack (DcMotorEx)
* Sensors:
  * imu (IMU) - An Inertial Measurement Unit
* Vision:
  * Webcam1 (WebcamName) - A standard webcam 
## Program Logic and Features 
### AprilTag Localization: 
The OpMode uses the AprilTagProcessor to detect and identify AprilTags in the camera's view. It specifically looks for an "Obelisk" tag (IDs 21, 22 or 23) and a "Goal" tag (either ID 24 for Red Alliance or ID 20 for Blue Alliance). 
### Coordinate System: 
The robot's position and heading are calculated based on the detected AprilTags. It uses a corrected pose that accounts for the camera's mounting offset relative to the robot's center. 
### Proportional Control: 
A P-controller is used to calculate the necessary motor power to correct for errors in position and heading. This allows the robot to smoothly approach its target waypoint while maintaining a desired orientation. 
### Finite State Machine (FSM): 
The RobotState enum defines the distinct stages of the robot's autonomous routine. The robot's control flow progresses through these states sequentially, with each state representing a specific task. 
* _SCAN_OBELISK_: The robot scans for the obelisk using AprilTags.
* _POSITION_FOR_GOAL_: The robot drives to a predefined waypoint to get into a good position relative to the alliance goal.
* _SCAN_GOAL_: The robot scans for the alliance's goal AprilTag to get a precise location.
* _DRIVE_TO_GOAL_: The robot uses the detected goal's AprilTag to drive to the final launch position.
* _LAUNCH_: The robot executes the artifact launch sequence.
* _WAIT_FOR_LAUNCH_: The robot pauses to allow the launch sequence to complete before moving on.
* _LEAVE_: The robot moves to a designated final waypoint after completing the main tasks.
* _COMPLETE_: The robot has finished its entire autonomous routine and enters an idle state. 

These states are organized into a sequence (`autoSequence`) that the robot follows step by step during the autonomous period. 

## User Guide: 
### Driver Hub Interface 
Pre-Match Setup 
* Select OpMode: 
  On the Driver Hub, select the AutoPreviewEvent OpMode from the list. 
* Choose Alliance: 
  Before pressing START, the telemetry screen will display a message prompting you to choose your alliance. 
* Press X or □ on Gamepad 1 for the Red Alliance. 
* Press B or ○ on Gamepad 1 for the Blue Alliance. 
The Driver Hub's telemetry will update to show your current selection. 
During the Autonomous Period 
Once you press START, the OpMode will begin executing. The telemetry on the Driver Hub will provide real-time feedback on the robot's status and performance. This is critical for debugging and tuning. 

The telemetry will show the following information:
* **Current State**: The current state of the robot's FSM (e.g., FIND_OBELISK, DRIVE_TO_GOAL). 
* **Current Location**: The robot's estimated position and heading in the field's coordinate system (e.g., X=12.5, Y=24.1, Heading=90.3). 
* **Target Waypoint**: The robot's current target position and heading for its navigation. 
* **Error**: The difference between the robot's current location and its target (e.g., X=-0.5, Y=1.2, Heading=1.5). These values represent how far the robot is from its target. 
* **Motor Power**: The calculated power values being sent to the drive motors for axial (forward/backward), lateral (strafe), and yaw (turning) movement. 

<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>