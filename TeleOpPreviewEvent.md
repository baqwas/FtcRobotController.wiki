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
| `selectAllianceColor()` | Private Custom Method | Pre-run Configuration: Prompts the user to select the Alliance Color (Red/Blue) using `gamepad1` inputs before `waitForStart()`. Dynamically sets the `ALLIANCE_GOAL_TAG_ID` used for vision targeting. | 
| `initializeHardware()` | Private Custom Method | Hardware Initialization: Maps all devices (`DcMotor, DcMotorEx, IMU, Servo`) from the hardware map. Configures motor directions, sets DcMotorEx (launcher) to `RUN_USING_ENCODER` for velocity control, and sets `ZeroPowerBehavior` for drivetrain motors. | 
| `initializeVision()` | Private Custom Method | Vision Initialization: Creates and configures the `AprilTagProcessor` and the `VisionPortal`. Sets the camera (`Webcam 1`) and resumes video streaming to make detections available immediately. | 


