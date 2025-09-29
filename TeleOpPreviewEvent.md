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
  * Sending periodic telemetry updates to the Driver Station. 
  * Pausing execution for a short period (`sleep(100)`) to prevent excessive processor consumption and ensure smooth telemetry updates. 
#### Termination Phase 
* The `while` loop continues to run until the `opModeIsActive()` condition becomes false. This happens when the user presses the "Stop" button on the Driver Station or the match timer expires. 
* Once the loop terminates, the `runOpMode()` method completes, and the OpMode exits gracefully. 
