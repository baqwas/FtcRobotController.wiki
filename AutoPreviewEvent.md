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

These states are organized into a sequence (`autoSequence`) that the robot follows step by step during the autonomous period. Based on the RobotState enumeration and the runAutonomousRoutine method in the provided Java OpMode, here are the functions and operations the robot performs in each of its finite states: 
#### SCAN_OBELISK 
* The robot attempts to find and identify the obelisk using a set of predefined AprilTag IDs (21, 22, 23). 
* It calls `getFirstDetectedTag()` to search for these specific tags. 
* If an obelisk tag is found, the robot calls `driveToAprilTag()` to navigate toward it, stopping at a specified `LAUNCH_DISTANCE_INCHES`. 
* If no obelisk is detected, the robot logs a warning and proceeds to the next state without driving. 
* The state transition is unconditional; the robot moves to the next state regardless of whether a tag was found, preventing it from getting stuck. 
#### POSITION_FOR_GOAL 
* The robot retrieves a fixed `Waypoint` based on the pre-selected alliance and starting position. 
* It then calls the `driveToWaypoint()` function to navigate to this specific `x`, `y`, and `heading` on the field. 
* This state's purpose is to get the robot into a good general location before attempting to scan for the final goal. 
#### SCAN_GOAL 
* The robot scans for the specific AprilTag corresponding to its alliance's goal (`RED_GOAL_TAG_ID` or `BLUE_GOAL_TAG_ID`). 
* It calls `getFirstDetectedTag()` with a single tag ID to find the goal. 
* If the goal tag is found, the robot progresses to the next state. 
* If the tag is not found, the robot logs a warning and pauses for 500 milliseconds before retrying the scan, allowing for a more robust detection loop. 
#### DRIVE_TO_GOAL 
* The robot attempts to get a precise location on the alliance goal AprilTag. 
* If a detection is successful, it calls `driveToAprilTag()` to drive to a final launch position relative to the tag, stopping at `LAUNCH_DISTANCE_INCHES`. This provides highly accurate navigation. 
* If the tag is lost during this state, the robot falls back to a fixed goal waypoint and calls `driveToWaypoint()` to get as close as possible using dead reckoning. 
#### LAUNCH 
* The robot executes its artifact-launching sequence. 
* It performs a simple loop that calls a placeholder `launch()` method a set number of times (`ARTIFACTS_TO_LAUNCH`, which is 3). 
* A LAUNCH_DELAY_MS is included to provide a pause between each launch, allowing the robot's mechanism to reset. 
#### WAIT_FOR_LAUNCH
* This is a simple delay state. 
* The robot pauses for 1000 milliseconds to ensure the launching sequence is fully completed before moving on to the final actions. 
#### LEAVE 
* The robot drives to a final `LEAVE_WAYPOINT` on the field. 
* This action is used to move the robot out of the way of other robots or to a safe, designated spot on the field to end the match. 
### Waypoints 
The uploaded OpMode defines a series of initial Waypoints that serve as key navigational points for the robot's autonomous routine. These are structured in HashMaps based on the robot's selected alliance and starting position. 
#### Red Alliance Waypoints 
* _redStartWaypoints_: These are waypoints for the robot's starting positions on the Red Alliance side. Each position (POS1, POS2, POS3) has a unique x, y, and heading to orient the robot correctly at the beginning of the match. 

 | Position | x   |   y | heading | 
 |:---------|----:|----:|---------| 
 | POS1 | -36 | 36 | 45 | 
 | POS2 | -36 | 36 | 45 | 
 | POS3 | -36 | 36 | 45 | 
 
* _redGoalWaypoints_: These are waypoints the robot will drive to before or during the process of launching artifacts at the Red Alliance goal. 
 
| Position | x | y | heading | 
|:---------|:-------------:|------:|------:| 
| POS1 | -36 | 36 | 45 | 
| POS2 | -36 | 36 | 45 | 
| POS3 | -36 | 36 | 45 | 

#### Blue Alliance Waypoints
* _blueStartWaypoints_: These are the starting waypoints for the Blue Alliance side, mirroring the Red Alliance setup but with different coordinates. 
 
| Position | x | y | heading | 
|:---------|:-------------:|------:|------:| 
| POS1 | -12 | 12 | 0 | 
| POS2 | -36 | 36 | 45 | 
| POS3 | -30 | 60 | 35 | 

* _blueGoalWaypoints_: These are the waypoints for the Blue Alliance goal, corresponding to the three starting positions. 
 
| Position | x | y | heading | 
|:---------|:-------------:|------:|------:| 
| POS1 | -36 | 36 | 45 | 
| POS2 | -36 | 36 | 45 | 
| POS3 | -36 | 36 | 45 | 

#### Shared Waypoints 
* _LEAVE_WAYPOINT_: This is a placeholder waypoint with coordinates (-48, 0, 0). Its purpose is to direct the robot to a designated final position after all tasks (like launching) are complete. This is used to move the robot out of the way or to a specific end-of-match location. 
 
| Position | x | y | heading | 
|:---------|:-------------:|------:|------:| 
| LEAVEPOS1 | -48 | 24 | 0 | 

## User Guide: 
These instructions detail the procedure for selecting the team's autonomous strategy (Alliance and Starting Position) before the match begins, and what to expect during the autonomous period. 
1. **OpMode Selection (Before Match)** 
   1. **Select the OpMode**: On the Driver Hub, scroll through the list of Autonomous OpModes (left pane, left drop-down) and select **Preview Event** 
   2. **Press INIT**: Press the **INIT** button. The Status pane will display: 
```
Status: Ready for Selection 
```
2. **Strategy Selection (using Gamepad1)** 
While the robot is initialized and waiting for the match to start, the drive team must use **Gamepad 1** to select Alliance color and starting position. 

| Setting | Gamepad Button | Status Message | 
|---------|----------------|----------------| 
| Alliance: **RED** | **X** Square □ | `Alliance: RED` | 
| Alliance: **BLUE** | **B** Circle ◯ | `Alliance: BLUE` | 
| Position: **POS1** | **D-Pad UP** | `Position: POS1` | 
| Position: **POS2** | **D-Pad RIGHT** | `Position: POS2` | 
| Position: **POS3** | **D-Pad DOWN** | `Position: POS3` |  

_Example Selection_: If you press **B** and **D-Pad Up**, the status message will be: `Current selection: Alliance: BLUE, Position: POS1` 

3. **Camera Stream Check** DO NOT SKIP THIS STEP at the start of the match 

   1. **Open the Drop-Down Menu**: On the Driver Hub, in the upper-right corner of the user interface, tap the **three-dot ellipsis menu (⋮)** 
   2. **Select Camera Stream**: Scroll down the list and select `Camera Stream` 
   3. **Refresh the Image**: If necessary, manual touch the image display area on the screen 
   4. **Confirm AprilTag Detection**: If the AprilTag is in view, its ID will be displayed. If there is no image, repeat step 3 or you may have to adjust the camera view to improve the light incidence. **DO NOT** tell the FTA or Head Referee that you are ready until you can detect a valid AprilTag ID.
   5. **Exit the Preview**: After the AprilTag ID is correctly identified, open the three-dot menu and select Camera Stream again to toggle off the preview mode. The OpMode will now be ready for you to start the match and you may not inform the FTA or Head Referee that you are ready. 

4. **Execution Sequence (after match start)** 
Once the match timer starts, and you press **START**, the robot will follow this sequence: 

| Phase | Description | Key Action/Message | 
|-------|-------------|--------------------| 
| **Phase 1: Preparation** | The robot will identify the AprilTag ID | `Status: Initialized - Target Tag ID: 20` | 
| **Phase 2: Drive to Goal (Alignment)** | The robot attempts to find AprilTag ID 20 (the target goal) and uses a P-Control loop to drive, strafe, and turn for alignment. | **Searching**: `Status: Searching for Tag ID 20...` **Tracking**: Displays Camera Range, Bearing, Elevation. **End**: `Status: Target Reached!` | 
| **Phase 3: Launch ARTIFACTS** | The robot executes a placeholder launch sequence. | `Status: PHASE 3: Launching Artifacts... ACTION: LAUNCHING ARTIFACTS @ 1.00 power` | 
| **Phase 4: Strafe** | The robot moves left using a time-based command. | `Status: PHASE 4: Strafing Left 12 inches...` | 
| **Phase 5: Complete** | The robot stops all movement and the program ends. | `Status: Autonomous Complete.` | 

#### Important Notes 
- **Mecanum Drive**: The code assumes a standard Mecanum configuration with a reversed direction for the Left motors (`motorLeftFront and motorLeftBack`). 
- **Placeholder Movement**: The strafeLeft(12.0, 0.4) function is a time-based movement and will not be accurate across different battery levels or floor surfaces. It is a simplified placeholder till the Programming team is ready to assume greater responsibilities. 
- **Camera Name**: The code looks for a webcam named `Webcam 1`. If the camera is named differently in the configuration then an Exception will be raised. 
- **Vision Failure**: If the visionPortal fails to initialize for any reason, the robot will skip Phase 2 and move directly to Phase 3 (Launch Artifacts).
- **Starting Position**: Need to test all three starting positions. 




<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>