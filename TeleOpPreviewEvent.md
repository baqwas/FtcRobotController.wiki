## Processing Workflow 
The process workflow in this OpMode follows the standard _LinearOpMode_ lifecycle provided by the FIRST Tech Challenge SDK. The workflow is a sequence of distinct phases: 
* initialization, 
* waiting for the match to start, 
* running the main control loop, and 
* termination. 
#### Initialization Phase 
* The `runOpMode()` method is called once when the OpMode is selected on the Driver Station. 
* The code inside this method but before `waitForStart()` executes. 
* The OpMode sends an "_Initialized_" status to the Driver Station via `telemetry.addData()`, providing user feedback that the program has loaded successfully. 
#### Waiting for Match Start 
* The program pauses its execution at the `waitForStart()` method. 
* This is a blocking call that stops all further code execution until the user presses the **Play** button on the Driver Station. 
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
#### Helper and Utility Methods 

| Function/Method Name | FTC SDK/Java Classification | Primary Function / Role in OpMode |
|----------------------|-----------------------------|-----------------------------------| 
| `calculateTargetVelocity(double range)` | Private Custom Method | **Kinematics Calculation**: Uses the provided `range` (distance to the goal) to calculate the required launch velocity (in ticks per second) using a predefined quadratic equation. The result is used as the target for `DcMotorEx.setVelocity()`. | 
| `findGoalTag()` | Private Custom Helper | **Vision Processing**: Searches the current list of detections provided by the `AprilTagProcessor` to find the specific Alliance Goal Tag (`ALLIANCE_GOAL_TAG_ID`) and returns its data structure. | 
| `driveTowardsAprilTag(AprilTagDetection detection)` | Private Custom Helper | **Proportional Driving**: Calculates motor power adjustments based on the target AprilTag's pose data (Range, Bearing, Yaw) to drive the robot directly toward the goal. | 
| `stopDriveMotors()` | Private Custom Helper | **Safety Control**: Sets the power of all four drive motors to `0.0` to ensure the robot stops immediately. |

## Gamepad Assignments 
Here is a summary of all the gamepad buttons and sticks used in the OpMode and their corresponding actions. The controls are split between **Gamepad 1** (Driving and Navigation) and **Gamepad 2** (Mechanisms). 
### Gamepad 1 (Drive and Navigation) 

| Button/Stick | Function/Subsystem | Action | 
|--------------|--------------------|--------| 
| **Left Stick Y** | Field-Centric Drive | Controls **Forward/Backward** movement (Translation) | 
| **Left Stick X** | Field-Centric Drive | Controls **Left/Right Strafe** movement (Translation) | 
| **Right Stick X** | Field-Centric Drive | Controls **Rotation** (Yaw) | 
| **A Button** | Field-Centric Drive | **Resets the IMU Yaw** (robot's heading) to zero that re-aligns the field-centric drive system | 
| **B Button** | Alliance Selection / Auto-Navigation | **Pre-Run**: Selects the **Red Alliance**. **TeleOp**: Toggles **Auto-Navigation Mode** (starts/stops the robot's automatic approach to the Alliance GOAL AprilTag) |
| **X Button** | Alliance Selection | **Pre-Run**: Selects the **Blue Alliance** | 
### Gamepad 2 (Mechanisms and Subsystems) 

| Button/Stick | Function/Subsystem | Action | 
|--------------|--------------------|--------| 
| **Left Trigger (LT)** | Intake Subsystem | Controls the **Intake** motor power for collecting artifacts. (Power is proportional to trigger press) | 
| **Right Trigger (RT)** | Intake Subsystem | Controls the **Outtake** (reversing the intake motor) to reject artifacts. (Power is proportional to trigger press) | 
| **X Button** | Launcher Subsystem | **Starts the Launcher Spin-Up** (sets the `DcMotorEx` to the velocity calculated for the target distance). Also used to return to the `SPINNING_UP` state from `RELOADING`. | 
| **B Button** | Launcher Subsystem | **Fires the Artifact**. Once the launcher is spinning, this opens the `servoGate` to launch the artifact. | 
| **Y Button** | Launcher Subsystem | **Emergency Stop/Shutdown** for the launcher, forcing it back to the `IDLE` state and setting motor velocity to zero. | 
| **D-Pad Up** | Elevator Subsystem (Placeholder) | **Raises the Elevator/Slides** (Sets motor power to a positive value). | 
| **D-Pad Down** | Elevator Subsystem (Placeholder) | Lowers the Elevator/Slides (Sets motor power to a negative value). | 

## Control Algorithms 
### Sensor Fusion in `driveTowardsAprilTag()` - Three-Axis P-Control 
This chart illustrates how the three vision inputs are independently processed using P-Control and then combined (fused) to create the final, unified drive command: 

| Step | Sensor Data / Input | Calculation (P-Control) | Output Motion Component | 
|------|---------------------|-------------------------|-------------------------| 
| 1. Depth Control | Range Error (ftcPose.range - 6.0 in) | Range Drive = Range Error ×0.1 | Forward / Backward Power | 
| 2. Lateral Control | Bearing Error (ftcPose.bearing) | Strafe Drive = Bearing Error ×0.02 | Strafe Left / Right Power | 
| 3. Alignment Control | Yaw Error (ftcPose.yaw) | Turn Drive = Yaw Error ×0.015 | Rotation (Turning) Power | 
| FUSION | All three Drive Powers | motorPower = RangeDrive + StrafeDrive + TurnDrive | Combined Motor Commands (Sent to Mecanum Wheels) | 
<img width="3840" height="3140" alt="driveTowardsAprilTag-1" src="https://github.com/user-attachments/assets/3dd905e5-5a96-45c5-8947-66ec5f098152" />

This process demonstrates sensor fusion because the final decision for robot movement (which motors get which power) is an aggregate of three distinct, simultaneous environmental measurements. 
### `handleAutoNavigation()` State Machine Logic 
This logic controls the on/off state of the vision-based autonomous movement.  
```
+----------------+
|  IDLE (MANUAL) |
| (Default State)|
+-------+--------+
        |
        |  1. Gamepad 1 B Pressed
        |     AND Target Visible
        |
        v
+----------------+
| ACTIVE (Auto)  |
| (Vision Track) |
+-------+--------+
        |
        |  2. Drive Towards Tag
        v
+------------------------------------------------+
| Termination Check (In `driveTowardsAprilTag()`) |
+------------------+-----------------------------+
   |                |                       |
   | Success        | User Override         | Vision Lost
   | (Range Error < 0.5) | (Gamepad 1 B Pressed) | (Detection == null)
   v                v                       v
+----------------+  +----------------+  +----------------+
| END_NAV        |  | TOGGLE_OFF     |  | FAIL (Stop)    |
| (Nav Complete) |  | (Manual Return)|  | (Error Logged) |
+----------------+  +----------------+  +----------------+
   |                |                       |
   +----------------+-----------------------+
                    |
                    v
          +----------------+
          |  IDLE (MANUAL) |
          +----------------+ 
```
#### Detailed State Table 

| State | Condition to Enter | Action Taken in State | Condition to Exit | Next State | 
|-------|--------------------|-----------------------|-------------------|------------| 
| IDLE | OpMode Start / Termination | Robot runs with `handleFieldCentricDrive()` | `gamepad1.b` is pressed | ACTIVE | 
| ACTIVE | `gamepad1.b` press from IDLE | Repeatedly calls `findGoalTag()` and `driveTowardsAprilTag(`) | 1. `ftcPose.range` is met (success). 2. `gamepad1.b pressed` (override). 3. Tag is lost (`null` detection). | IDLE | 
<img width="3840" height="2842" alt="driveTowardsAprilTag-2" src="https://github.com/user-attachments/assets/63d20c36-4d3b-43c9-b130-6288a904758a" />

## User Instructions 
### Gamepad 1 Driver 
The `handleAutoNavigation()` system is designed to take momentary control of the drive system to execute a precise alignment maneuver. 
#### Enabling Auto-Navigation Mode 
This mode attempts to automatically drive the robot towards the pre-selected Alliance GOAL AprilTag. 

| Control | Action | When to Use | Robot Behavior | 
|---------|--------|-------------|----------------| 
| **B Button** (Once) | **Activate AutoNav** | When the Alliance GOAL AprilTag is visible in the camera, and you want to lock the robot onto the target for a precise launch position. | The robot will immediately stop responding to the joysticks and will begin moving itself forward, strafing, and rotating to reach a fixed position 6 inches away from the target tag. | 
#### Managing the Robot in Auto-Navigation Mode (Active)  
Once AutoNav is active, the robot is in a closed-loop control system. **The joysticks are disabled**. 

| Control | Action | Purpose | **CRITICAL Behavior** |
|---------|--------|---------|-----------------------| 
| **All Joysticks** | **No Effect** | The `handleFieldCentricDrive(`) module is bypassed when `isAutoNavActive` is true. Do not attempt to move the robot with the sticks. | The robot ignores all manual drive inputs. | 
| **B Button** (Once) | **Override/Cancel** | Press this button if the robot is moving incorrectly, if you need to reposition manually, or if the target tag becomes obscured. | Immediately stops all drive motors and returns control to the joysticks. This is your safety stop. | 

#### Success and Exit 
The Auto-Navigation sequence ends automatically when the robot successfully reaches the target distance (within 0.5 inches of PRESET inches away from the tag). 
* **Indicator**: The robot will stop moving, and the telemetry will show "_AutoNav Status: Reached Target Position!_"
* **Next Step**: Once the robot stops, control is automatically returned to the `handleFieldCentricDrive()` module, and the joysticks are immediately re-enabled for manual driving. 
#### Drive Controls (When AutoNav is OFF) 
When AutoNav is **NOT** active (default mode), you have full Field-Centric Control: 
* **Left Stick**: Movement (**Y** for Forward/Backward and **X** for Strafe) 
* **Right Stick X**: Rotation 
* **A Button**: Reset the robot's Forward direction (Yaw). This is essential for maintaining accurate Field-Centric movement.
## Robot Control during TeleOp 
This section summarizes all controls for the Gamepad 1 Operator (Drive) and the Gamepad 2 Operator (Mechanisms) during the TeleOp period. 
### Pre-Start Configuration (prior to selecting **START**) 
Action Required by Gamepad 1 Driver: Select the Alliance Color 

| Control | Action | Note | 
|---------|--------|------| 
| B Button | Select Red Alliance | Sets the launcher target to the `RED_GOAL_TAG_ID` (e.g., 24). | 
| X Button | Select Blue Alliance | Sets the launcher target to the `BLUE_GOAL_TAG_ID` (e.g., 20). | 
| Telemetry Check | Verify Selection | Look at the Driver Station telemetry to confirm "Selected Alliance" and "Goal Tag ID" are correct before pressing **START**. | 
### Gamepad 1: Drivetrain and Navigation (Primary Driver) 
This gamepad controls the movement of the robot using Field-Centric Drive and initiates the automated targeting sequence. 

| Control | Function | Details & Notes | 
|---------|----------|-----------------| 
| **Left Stick** | **Field-Centric Translation** | Pushes the robot **Forward/Backward** (Y-axis) and **Strafe Left/Right** (X-axis) relative to the field, regardless of the robot's current heading. | 
| **Right Stick (X-Axis)** | **Rotation (Yaw)** | Rotates the robot in place around the center axis. | 
| **A Button** | **Reset Yaw** | **CRITICAL**: Press this button when the robot is facing the desired "Forward" direction to re-align the Field-Centric coordinate system. | 
| **B Button** | **Auto-Navigation Toggle** | **Press 1**: Activates AutoNav. Robot stops manual input and uses AprilTag vision to automatically drive to a fixed distance (6 inches) from the Alliance GOAL tag. **Press 2 (or on Success)**: Deactivates AutoNav and returns control to the joysticks. | 
| **All Joysticks** | **DISABLED** | **NOTE**: When AutoNav is **ACTIVE**, the joysticks are ignored. Use the **B** button to cancel and regain control. | 
### Gamepad 2: Mechanisms and Subsystems (Secondary Driver) 
This gamepad controls the intake, velocity-controlled launcher, and the elevator slides. 

| Control | Function | Details & Subsystem State Notes | 
|---------|----------|---------------------------------| 
| **Left Trigger (LT)** | **Intake In** | Runs the intake motor to collect artifacts. Power is proportional to how far the trigger is pressed. | 
| **Right Trigger (RT)** | **Outtake / Reject** | Reverses the intake motor. Power is proportional to how far the trigger is pressed. |
| **X Button** | **Launcher Spin-Up / Ready** | **Initial Press**: Transitions the launcher to the `SPINNING_UP` state. The motor uses the AprilTag distance to set the precise required velocity via PID control. | 
| **B Button** | **Launch / Fire Gate** | Transitions the launcher to the `FIRING` state. Opens the `servoGate` for 0.5 seconds to eject the artifact, then automatically reloads. **Only works when the launcher is already spinning.** | 
| **Y Button** | **Launcher Emergency Stop** | Forces the launcher subsystem immediately to the `IDLE` state, stopping the launcher motor. Use to quickly power down the launcher. | 
| **D-Pad Up** | **Elevator Raise** | Runs the elevator motor to raise the linear slides. (_Currently uses power control; future versions will use encoder positions_). | 
| **D-Pad Down** | **Elevator Lower** | Runs the elevator motor to lower the linear slides. (_Currently uses power control; future versions will use encoder positions_). | 
#### Important Operational Notes 
* **Velocity Control is Distance-Based**: The velocity the launcher spins at (when pressing **X**) is not fixed. It is calculated in real-time based on the distance (Range) to the Alliance GOAL tag. If the tag is not visible, it will spin at a default velocity corresponding to 36 inches.

* **Telemetry is Your Friend**: Always monitor the Driver Station telemetry screen, especially when using AutoNav, to see the robot's current **Yaw**, **AutoNav Mode**, and the **Launcher Velocity** being targeted.

* **Modular Safety**: The systems are designed to be non-blocking. For example, you can raise the elevator (**G2 D-Pad Up**) while the primary driver is controlling movement (**G1 Left Stick**). 
Preset or Initial Constant Values 
The following values are hardcoded as constants or initial positions within the TeleOpPreviewEvent OpMode and may need to be calibrated or adjusted based on the robot's physical configuration, hardware setup, and field testing. 

| Constant/Variable | Section | Default Value | Purpose | 
|-------------------|---------|---------------|---------| 
| DRIVE_SPEED | DRIVE CONSTANTS | 0.5 | Maximum speed multiplier for translational movement. | 
| TURN_SPEED | DRIVE CONSTANTS | 0.3 | Maximum speed multiplier for rotational movement. | 
| INTAKE_OPEN_POS | AUXILIARY CONSTANTS | 0.8 | Servo position for the intake's open state. | 
| INTAKE_CLOSED_POS | AUXILIARY CONSTANTS | 0.2 | Servo position for the intake's closed state. | 
| SLIDES_MAX_POWER | AUXILIARY CONSTANTS | 0.75 | Maximum power for the vertical slides motor. | 
| TARGET_TAG_ID | VISION DECLARATIONS | 20 | The AprilTag ID the robot targets for auto-navigation and launcher velocity calculation. | 
| K<sub>p_RANGE</sub> | `runAutoNavigation()` | 0.05 | Proportional gain for range error during AprilTag tracking. | 
| K<sub>p_BEARING</sub> | `runAutoNavigation()` | 0.02 | Proportional gain for bearing (strafe) error during AprilTag tracking. | 
| K<sub>p_YAW</sub> | `runAutoNavigation()` | 0.015 | Proportional gain for yaw (turn) error during AprilTag tracking. | 
| targetRange | `runAutoNavigation()` | 10.0 | Desired final distance (in inches) from the target AprilTag for AutoNav. | 
| COEFF_A | QUADRATIC COEFFICIENTS | 0.005 | Coefficient for the Range<sup>2</sup> term in the launcher velocity equation. (_Requires Calibration_) | 
| COEFF_B | QUADRATIC COEFFICIENTS | 5.312 | Coefficient for the Range term in the launcher velocity equation. (_Requires Calibration_) | 
| COEFF_C | QUADRATIC COEFFICIENTS | 1050.0 | Intercept term in the launcher velocity equation. (_Requires Calibration_) | 
| selectedAlliance | CONTROLS AND STATE | **RED** | Initial alliance selection before pre-match input. |