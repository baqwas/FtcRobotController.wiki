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
The OpMode uses the AprilTagProcessor to detect and identify AprilTags in the camera's view. It specifically looks for an "Obelisk" tag (ID 1) and a "Goal" tag (either ID 24 for Red Alliance or ID 20 for Blue Alliance). 
### Coordinate System: 
The robot's position and heading are calculated based on the detected AprilTags. It uses a corrected pose that accounts for the camera's mounting offset relative to the robot's center. 
### Proportional Control: 
A P-controller is used to calculate the necessary motor power to correct for errors in position and heading. This allows the robot to smoothly approach its target waypoint while maintaining a desired orientation. 
### Finite State Machine (FSM): 
The autonomous routine is managed by a state machine with the following states: 
* FIND_OBELISK: The robot searches for the Obelisk AprilTag. 
* DRIVE_TO_OBELISK: Once the tag is found, the robot navigates to a predefined distance from it. 
* FIND_GOAL: The robot then searches for the Alliance-specific Goal tag. 
* DRIVE_TO_GOAL: The robot navigates towards the Goal tag. 
* LAUNCH: The robot executes a launch action (this part is a placeholder and should be implemented by the user). 
* WAIT_FOR_LAUNCH: The robot pauses to allow the launch mechanism to complete. 
* COMPLETE: The autonomous routine is finished. 
## User Guide: 
### Driver Hub Interface 
Pre-Match Setup 
* Select OpMode: 
  On the Driver Hub, select the AutoPreviewEvent OpMode from the list. 
* Choose Alliance: 
  Before pressing START, the telemetry screen will display a message prompting you to choose your alliance. 
* Press X on Gamepad 1 for the Red Alliance. 
* Press B on Gamepad 1 for the Blue Alliance. 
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