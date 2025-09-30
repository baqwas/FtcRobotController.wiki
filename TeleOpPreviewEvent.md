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
| **Right Trigger (RT)** | Intake Subsystem	| Controls the **Outtake** (reversing the intake motor) to reject artifacts. (Power is proportional to trigger press) | 
| **X Button** | Launcher Subsystem | **Starts the Launcher Spin-Up** (sets the `DcMotorEx` to the velocity calculated for the target distance). Also used to return to the `SPINNING_UP` state from `RELOADING`. | 
| **B Button** | Launcher Subsystem | **Fires the Artifact**. Once the launcher is spinning, this opens the `servoGate` to launch the artifact. | 
| **Y Button** | Launcher Subsystem | **Emergency Stop/Shutdown** for the launcher, forcing it back to the `IDLE` state and setting motor velocity to zero. | 
| **D-Pad Up** | Elevator Subsystem (Placeholder) |	**Raises the Elevator/Slides** (Sets motor power to a positive value). | 
| **D-Pad Down** | Elevator Subsystem (Placeholder) | Lowers the Elevator/Slides (Sets motor power to a negative value). | 

## Control Algorithms 
### Sensor Fusion in `driveTowardsAprilTag()` 
### Three-Axis P-Control 
```mermaid
graph TD
    subgraph AprilTag Vision System (Input Sensor Data)
        A[Range (Distance Error)] --> |P-Gain (0.1)| B(Range Drive Power: Forward/Backward)
        C[Bearing (Strafe Error)] --> |P-Gain (0.02)| D(Strafe Drive Power: Left/Right)
        E[Yaw (Heading Error)] --> |P-Gain (0.015)| F(Turn Drive Power: Rotation)
    end

    subgraph Sensor Fusion & Motor Command
        B --> G{Sum & Clip Motor Powers}
        D --> G
        F --> G

        G --> H1[Motor Left Front]
        G --> H2[Motor Left Back]
        G --> H3[Motor Right Front]
        G --> H4[Motor Right Back]
    end

    H1 & H2 & H3 & H4 --> I(Robot Movement)
```

