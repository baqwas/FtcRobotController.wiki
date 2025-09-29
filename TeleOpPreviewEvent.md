## Processing Workflow 
The process workflow in this OpMode follows the standard _LinearOpMode_ lifecycle provided by the FIRST Tech Challenge SDK. The workflow is a sequence of distinct phases: 
* initialization, 
* waiting for the match to start, * running the main control loop, and 
* termination. 
#### Initialization Phase 
* The `runOpMode()` method is called once when the OpMode is selected on the Driver Station. 
* The code inside this method but before `waitForStart()` executes. 
* The OpMode sends an "_Initialized_" status to the Driver Station via `telemetry.addData()`, providing user feedback that the program has loaded successfully. 
#### Waiting for Match Start 
* The program pauses its execution at the `waitForStart()` method. 
* This is a blocking call that stops all further code execution until the user presses the "Play" button on the Driver Station. 
#### Main Control Loop 
* After `waitForStart()` returns, the program checks the `opModeIsActive()` condition. 
* The `while (opModeIsActive())` loop begins, which is the core of the TeleOp period. 
* Inside the loop, the robot performs its main tasks, such as: 
  * Calculating and displaying the elapsed time of the match. 
## OpMode Methods and Roles 

| Function/Method Name	| FTC SDK/Java Classification	| Primary Function / Role in OpMode | 
|-----------------------|-------------------------------|-----------------------------------| 
| `runOpMode()` | Overridden `LinearOpMode` Method | **OpMode Entry and Main Loop**: Executes the entire OpMode lifecycle. Calls initialization routines, waits for the 'Start' signal, and then continuously calls all the modular `handle...Subsystem()` methods within the `while (opModeIsActive())` loop. | 
| `opModeIsActive()` | Inherited from `LinearOpMode` | **Lifecycle Control**: Returns true as long as the OpMode is running and has not been stopped by the user or the time limit. It is the primary condition for the main control loop. | 
| `waitForStart()` | Inherited from `LinearOpMode` | **Synchronization**: Pauses execution until the user presses the **START** button on the Driver Station. |
| `idle()` | Inherited from `LinearOpMode` | **Multitasking Yield**: Pauses the current thread briefly to allow the robot controller's internal systems (like telemetry and loop scheduling) to update smoothly, ensuring the OpMode remains responsive. |
## Configuration and Initialization Methods 

| Function/Method Name	| FTC SDK/Java Classification	| Primary Function / Role in OpMode | 
|-----------------------|-------------------------------|-----------------------------------| 
| `selectAllianceColor()` | Private Custom Method | **Pre-run Configuration**: Prompts the user to select the Alliance Color (Red/Blue) using `gamepad1` inputs before `waitForStart()`. Dynamically sets the `ALLIANCE_GOAL_TAG_ID` used for vision targeting. | 
| `initializeHardware()` | Private Custom Method | **Hardware Initialization**: Maps all devices (`DcMotor, DcMotorEx, IMU, Servo`) from the hardware map. Configures motor directions, sets DcMotorEx (launcher) to `RUN_USING_ENCODER` for velocity control, and sets `ZeroPowerBehavior` for drivetrain motors. | 
| `initializeVision()` | Private Custom Method | **Vision Initialization**: Creates and configures the `AprilTagProcessor` and the `VisionPortal`. Sets the camera (`Webcam 1`) and resumes video streaming to make detections available immediately. | 
## Subsystem Control Methods (called in the Main Loop) 

| Function/Method Name	| FTC SDK/Java Classification	| Primary Function / Role in OpMode | 
|-----------------------|-------------------------------|-----------------------------------| 
| `handleFieldCentricDrive()` | Private Custom Subsystem | **Drivetrain Control**: Implements the core Mecanum drivetrain logic. Reads `gamepad1` sticks, retrieves the robot's heading from the `IMU`, and calculates motor powers for field-centric movement. | 
| `handleIntakeSubsystem()` | Private Custom Subsystem | Intake Control: Controls the `motorIntake` power based on `gamepad2.left_trigger` (Intake) and `gamepad2.right_trigger` (Outtake). | 
| `handleLauncherSubsystem()` | Private Custom Subsystem | **Velocity-Controlled Launcher**: Executes the launch state machine (`IDLE`, `SPINNING_UP`, `FIRING`, `RELOADING`). It actively uses the results of `findGoalTag()` and `calculateTargetVelocity()` to set the motor speed via `motorLauncherEx.setVelocity()`. | 
| `handleElevatorSubsystem()` | Private Custom Subsystem | **Elevator/Slide Control** (_Placeholder_): Reads gamepad2.dpad_up and dpad_down to set the motorElevator power. Contains comments for future encoder-based implementation. | 
| `handleAutoNavigation()` | Private Custom Subsystem | **AutoNav Manager**: Toggles the automatic tracking mode using `gamepad1.b`. When active, it manages the flow, continuously attempting to locate the target AprilTag and calling `driveTowardsAprilTag()`. | 
| `sendTelemetryUpdates()` | Private Custom Method | Driver Feedback: Gathers data (Runtime, IMU Yaw, Status) and sends it to the Driver Station screen using the `telemetry` object. | 
## Subsystem Control Methods (Called in the Main Loop) 

| Function/Method Name | FTC SDK/Java Classification | Primary Function / Role in OpMode | 
|-----------------------|-------------------------------|-----------------------------------| 
| handleFieldCentricDrive() | Private Custom Subsystem | Drivetrain Control: Implements the core Mecanum drivetrain logic. Reads gamepad1 sticks, retrieves the robot's heading from the IMU, and calculates motor powers for field-centric movement. | 
| handleIntakeSubsystem() | Private Custom Subsystem | Intake Control: Controls the motorIntake power based on gamepad2.left_trigger (Intake) and gamepad2.right_trigger (Outtake). | 
| handleLauncherSubsystem() | Private Custom Subsystem | Velocity-Controlled Launcher: Executes the launch state machine (IDLE, SPINNING_UP, FIRING, RELOADING). It actively uses the results of findGoalTag() and calculateTargetVelocity() to set the motor speed via motorLauncherEx.setVelocity(). | 
| handleElevatorSubsystem() | Private Custom Subsystem | Elevator/Slide Control (Placeholder): Reads gamepad2.dpad_up and dpad_down to set the motorElevator power. Contains comments for future encoder-based implementation. | 
| handleAutoNavigation() | Private Custom Subsystem | AutoNav Manager: Toggles the automatic tracking mode using gamepad1.b. When active, it manages the flow, continuously attempting to locate the target AprilTag and calling driveTowardsAprilTag(). | 
| sendTelemetryUpdates() | Private Custom Method | Driver Feedback: Gathers data (Runtime, IMU Yaw, Status) and sends it to the Driver Station screen using the telemetry object. | 
## 
This is an analysis of the methods and functions within the provided TeleOpPreviewEvent.java OpMode, detailing their specific roles and connection to the FTC Robot Controller SDK.

The program is structured as a LinearOpMode using a modular approach where subsystems are executed in a non-blocking manner within the main control loop.

OpMode Methods and Roles

Function/Method Name	FTC SDK/Java Classification	Primary Function / Role in OpMode
|-----------------------|-------------------------------|-----------------------------------| 
runOpMode()	Overridden LinearOpMode Method	OpMode Entry and Main Loop: Executes the entire OpMode lifecycle. Calls initialization routines, waits for the 'Start' signal, and then continuously calls all the modular handle...Subsystem() methods within the while (opModeIsActive()) loop.
opModeIsActive()	Inherited from LinearOpMode	Lifecycle Control: Returns true as long as the OpMode is running and has not been stopped by the user or the time limit. It is the primary condition for the main control loop.
waitForStart()	Inherited from LinearOpMode	Synchronization: Pauses execution until the user presses the START button on the Driver Station.
idle()	Inherited from LinearOpMode	Multitasking Yield: Pauses the current thread briefly to allow the robot controller's internal systems (like telemetry and loop scheduling) to update smoothly, ensuring the OpMode remains responsive.

Configuration and Initialization Methods

Function/Method Name	FTC SDK/Java Classification	Primary Function / Role in OpMode
|-----------------------|-------------------------------|-----------------------------------| 
selectAllianceColor()	Private Custom Method	Pre-run Configuration: Prompts the user to select the Alliance Color (Red/Blue) using gamepad1 inputs before waitForStart(). Dynamically sets the ALLIANCE_GOAL_TAG_ID used for vision targeting.
initializeHardware()	Private Custom Method	Hardware Initialization: Maps all devices (DcMotor, DcMotorEx, IMU, Servo) from the hardware map. Configures motor directions, sets DcMotorEx (launcher) to RUN_USING_ENCODER for velocity control, and sets ZeroPowerBehavior for drivetrain motors.
initializeVision()	Private Custom Method	Vision Initialization: Creates and configures the AprilTagProcessor and the VisionPortal. Sets the camera (Webcam 1) and resumes video streaming to make detections available immediately.

#### Subsystem Control Methods (Called in the Main Loop)

Function/Method Name	FTC SDK/Java Classification	Primary Function / Role in OpMode
|-----------------------|-------------------------------|-----------------------------------| 
| `handleFieldCentricDrive()` | Private Custom Subsystem | **Drivetrain Control**: Implements the core Mecanum drivetrain logic. Reads `gamepad1` sticks, retrieves the robot's heading from the `IMU`, and calculates motor powers for field-centric movement. |
| `handleIntakeSubsystem()` | Private Custom Subsystem | **Intake Control**: Controls the `motorIntake` power based on `gamepad2.left_trigger` (Intake) and `gamepad2.right_trigger` (Outtake). | 
| `handleLauncherSubsystem()` | Private Custom Subsystem | **Velocity-Controlled Launcher**: Executes the launch state machine (`IDLE`, `SPINNING_UP`, `FIRING`, `RELOADING`). It actively uses the results of `findGoalTag()` and `calculateTargetVelocity()` to set the motor speed via `motorLauncherEx.setVelocity()`. | 
| `handleElevatorSubsystem()` | Private Custom Subsystem | Elevator/Slide Control (Placeholder): Reads `gamepad2.dpad_up` and `dpad_down` to set the `motorElevator` power. Contains comments for future encoder-based implementation. | 
| `handleAutoNavigation()` | Private Custom Subsystem | **AutoNav Manager**: Toggles the automatic tracking mode using `gamepad1.b`. When active, it manages the flow, continuously attempting to locate the target AprilTag and calling `driveTowardsAprilTag()`. | 
| `sendTelemetryUpdates()` | Private Custom Method | **Driver Feedback**: Gathers data (Runtime, IMU Yaw, Status) and sends it to the Driver Station screen using the `telemetry` object. | 
#### Helper and Utility Methods 

| Function/Method Name | FTC SDK/Java Classification | Primary Function / Role in OpMode |
|----------------------|-----------------------------|-----------------------------------| 
| `calculateTargetVelocity(double range)` | Private Custom Method | **Kinematics Calculation**: Uses the provided `range` (distance to the goal) to calculate the required launch velocity (in ticks per second) using a predefined quadratic equation. The result is used as the target for `DcMotorEx.setVelocity()`. | 
| `findGoalTag()` | Private Custom Helper | **Vision Processing**: Searches the current list of detections provided by the `AprilTagProcessor` to find the specific Alliance Goal Tag (`ALLIANCE_GOAL_TAG_ID`) and returns its data structure. | 
| `driveTowardsAprilTag(AprilTagDetection detection)` | Private Custom Helper | **Proportional Driving**: Calculates motor power adjustments based on the target AprilTag's pose data (Range, Bearing, Yaw) to drive the robot directly toward the goal. | 
| `stopDriveMotors()` | Private Custom Helper | **Safety Control**: Sets the power of all four drive motors to `0.0` to ensure the robot stops immediately. |

