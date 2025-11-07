# Welcome to the FtcRobotController wiki!

This repository is a fork. As my favorite philosopher, Yogi Berra, said, "_When you come to a fork on the road, take the fork._"

Some notes for self-study:

* [Android Debug Bridge](https://github.com/baqwas/FtcRobotController/wiki/Android-Debug-Bridge)
* [scrcpy](https://github.com/baqwas/FtcRobotController/wiki/scrcpy)  
* [Camera Calibration](https://github.com/baqwas/FtcRobotController/wiki/Camera-Calibration)

Some OpModes for training:
* Basic
* Concept
* Control
  * [BangBangController]() 
  * [PIDController](https://github.com/baqwas/FtcRobotController/wiki/PIDController) 
* hello
* [Holonomic](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)
* IMU
* Match 
  * Autonomous 
    * [AutoMeet1](https://github.com/baqwas/FtcRobotController/wiki/AutoMeet1) 
    * [AutoPreviewEventFusion](https://github.com/baqwas/FtcRobotController/wiki/AutoPreviewEventFusion) 
  * TeleOp
    * [TeleOpPreviewEvent](https://github.com/baqwas/FtcRobotController/wiki/TeleOpPreviewEvent) 
* Robot
* Sensor
* Utility
  * [Launcher Data Collector](https://github.com/baqwas/FtcRobotController/wiki/LauncherDataCollector)
  * [Mecanum Encoder Test](https://github.com/baqwas/FtcRobotController/wiki/MecanumEncoderTest)
* [Vision](https://github.com/baqwas/FtcRobotController/wiki/Vision)

## State Machine 
### Autonomous 
Using a state machine in a LinearOpMode is a common and robust approach for creating autonomous programs in the FIRST Tech Challenge. It allows you to break down a complex sequence of actions into discrete, manageable steps, and prevents the program from getting "stuck" waiting for a single action to complete. 

#### Core Concepts 
* **States**: Each state represents a specific action or a set of actions the robot needs to perform, such as "drive to a position," "deposit an artifact," or "turn to face a target." 
* **Transitions**: A transition is the change from one state to the next. This typically happens when a specific condition is met, such as a motor reaching its target position, a timer expiring, or a sensor detecting an object. 
* **LinearOpMode**: The runOpMode() method in a LinearOpMode provides a single, sequential thread of execution, making it ideal for implementing a state machine. The while (opModeIsActive()) loop is where the state machine logic is continuously checked and executed. 
#### Autonomous State Machine Example 
A basic autonomous routine might involve scoring ARTIFACTs and then parking. A state machine can handle this efficiently. The following example outlines a possible state machine implementation. 
We will use an enum to define the different states. This makes the code more readable and less prone to errors. 

```
public enum RobotState {
    START,
    MOVE_TO_GOAL,
    SCORE_ARTIFACT,
    MOVE_TO_PAUSE,
    DONE
}
```

The runOpMode() method will contain a while loop that continuously checks the current state and executes the corresponding code.

#### Code Snippet 

```
@Autonomous(name="Preview Event", group="Test", preload="DecodeTeleOp")
public class DecodeAuto extends LinearOpMode {
...
    @Override
    public void runOpMode() {
...
        waitForStart();
        // Loop while the OpMode is active and not stopped
        while (opModeIsActive() && !isStopRequested()) {
...
            switch (currentState) {
                case START:
...
                    break;
                case MOVE_TO_GOAL:
...
                    break;
                case SCORE_ARTIFACT:
...
                    break;
                case PARK_AT_PAUSE:
...
                    break;
                case DONE:
...
                    break;
            }
        }
    }
    
    /**
     * A helper method to drive to a position. 
     * This is a simplified example and would need PID control for accuracy.
     */
    private boolean driveToPosition(int distanceInches) {
...
        return !leftDrive.isBusy() && !rightDrive.isBusy(); 
    }
}
```

### TeleOp 
While state machines are most commonly associated with autonomous programming, they are also incredibly useful for a well-structured and reliable TeleOp program. In TeleOp, a state machine can: 
* **Automate** complex actions: Instead of a driver having to manually control multiple motors and servos for a single task (e.g., scoring an artifact), a state machine can handle the sequence of movements with a single button press. 
* **Prevent** "_race conditions_": It ensures that the robot completes one action before attempting the next. For example, the robot won't try to close a claw before an arm is in the correct position. 
* **Simplify** driver control: By abstracting complex actions into states, the driver can focus on high-level strategy and movement, rather than the minutiae of controlling each mechanism. 
* **Enable** multitasking: While a LinearOpMode is single-threaded, a state machine can give the impression of multitasking by rapidly switching between checking the state of different systems. 

A TeleOp state machine could be used for tasks like: 
* **Artifact Scoring**: Automating the entire sequence of raising an arm, extending a scoring mechanism, and releasing the artifact. 
* **Classifier Management**: Triggering the process of opening the gate to clear the classifier once a certain condition is met (e.g., after scoring a set number of artifacts). 
* **Endgame Maneuvers**: Managing the sequence of movements required to extend or reconfigure the robot for the endgame challenge. 
### TeleOp State Machine Example: Automated Scoring 
This example illustrates a state machine for an automated scoring sequence, triggered by a single button press. The driver will still control the drivetrain with the joysticks. 
We will use a separate class to manage the state machine for a specific subsystem (in this case, the intake and outtake), keeping the main OpMode code clean. 
### Define the States 
We'll define the states for the scoring mechanism as an _enum_. 

```
// A simple enum to represent the states of our scoring mechanism
public enum ScoringState {
    IDLE,
    INTAKE_ARTIFACT,
    RELEASE_ARTIFACT,
    RELEASE_GATE,
    RAISE_CHASSIS,
    DONE
}
```
### Implement the State Machine Class 
Create a class to encapsulate the state machine logic for the scoring mechanism. This makes the code modular and reusable. 
```
public class ScoringStateMachine { 
...
    public ScoringStateMachine(DcMotorEx arm, DcMotorEx slide, Servo claw) {
...
    }
    
    // Method to trigger the sequence
    public void startScoring() {
...
    }

    // The main update method to be called in the OpMode loop
    public void update() {
        switch (currentState) {
            case IDLE:
                // Do nothing, wait for a trigger
                break;
            case RAISE_ARM:
...
                break;
            case INTAKE_ARTIFACT:
...
                break;
            case RELEASE_ARTIFACT:
...
                break;
            case RELEASE_GATE:
...
                break;
            case RAISE_CHASSIS:
...
                break;
            case DONE:
...
                break;
        }
    }
    public ScoringState getCurrentState() {
        return currentState;
    }
}
```
### Integrate into the main TeleOp OpMode 
Now, the main TeleOp program can be simple and readable. It will handle the primary drive train and use the state machine to manage the scoring mechanism. 
```
@TeleOp(name="Preview Event", group="Test")
public class DecodeTeleOp extends LinearOpMode {
...
    @Override
    public void runOpMode() {     
...
        // Initialize the state machine with hardware
        scoringMachine = new ScoringStateMachine(...);
        // Wait for the game to start
        waitForStart();
        while (opModeIsActive()) {
            
            // **Driver Control Logic (Not part of the state machine)**
            double drive = -gamepad1.left_stick_y;
            double turn  = gamepad1.right_stick_x;
            leftDrive.setPower(drive + turn);
            rightDrive.setPower(drive - turn);
            
            // **State Machine Trigger Logic**
            // Trigger the scoring sequence with a button press
            if (gamepad2.a) {
                scoringMachine.startScoring();
            }
            
            // **Manual Control Override**
            // If the state machine is idle, allow manual control
            if (scoringMachine.getCurrentState() == ScoringState.IDLE) {
...
                // Manual slide control
                // (additional logic here)
            }
            // **Run the State Machine**
            // This single line of code handles the entire scoring sequence
            scoringMachine.update();
            // Telemetry to track the state
            telemetry.addData("Current Scoring State", scoringMachine.getCurrentState());
            telemetry.update();
        }
    }
}
```
### Key Takeaways 
* The `runOpMode()` loop is the core of your TeleOp program and should execute as fast as possible. 
* The state machine's `update()` method is called on every loop, allowing it to continuously check its conditions and progress through its states without blocking the rest of the code (like the drivetrain control). 

By putting the state machine logic in a separate class, you make your main TeleOp file more readable and easier to debug. 
You can add manual overrides to your state machine for when drivers need to take direct control, as shown in the example's `if (scoringMachine.getCurrentState() == ScoringState.IDLE)` block.

# Gamepad Button Correspondence Table 
This table maps the common button names used in the FTC SDK (which primarily uses Xbox terminology) to their physical counterparts on a PlayStation-style controller. 

| FTC SDK Name (Xbox Layout) | PlayStation (PS4/PS5) Button | Common Function (Mecanum Drive) |
|----------------------------|------------------------------|---------------------------------|
| A | Cross (X) | General action, often used for intake/outtake |
| B | Circle (O) | General action, often used to stop a mechanism | 
| X | Square (□) | General action, often used for a secondary toggle | 
| Y | Triangle (△) | General action, often used for arm/lift presets | 
| dpad_up | D-Pad Up | Manual adjustment, fine control | 
| dpad_down | D-Pad Down | Manual adjustment, fine control | 
| dpad_left | D-Pad Left | Manual adjustment, fine control | 
| dpad_right | D-Pad Right | Manual adjustment, fine control | 
| left_bumper | L1 / LB | Mechanism activation (e.g., lower arm) | 
| right_bumper | R1 / RB | Mechanism activation (e.g., raise arm) | 
| left_trigger | L2 / LT | Analog input, often for speed scaling or smooth control | 
| right_trigger | R2 / RT | Analog input, often for speed scaling or smooth control | 
| left_stick_x | Left Stick (X-axis) | Mecanum Strafe (side-to-side movement) | 
| left_stick_y | Left Stick (Y-axis) | Mecanum Drive (forward/backward movement) |
| right_stick_x | Right Stick (X-axis) | Mecanum Turn (rotation/yaw) | 
| right_stick_y | Right Stick (Y-axis) | Secondary mechanism control (e.g., fine lift control) | 
| left_stick_button | L3 / Left Stick Click | Toggle or quick reset function | 
| right_stick_button | R3 / Right Stick Click | Toggle or quick reset function | 
| start | Options | Used to start or exit certain sub-modes (like the alliance selection in your `TeleOpPreviewEvent`)
| back | Share / Select | Used for utility functions or mode switching | 
