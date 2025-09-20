# Welcome to the FtcRobotController wiki!

This repository is a fork. As my favorite philosopher, Yogi Berra, said, "_When you come to a fork in the road, take the fork._"

Some notes for self-study:

* [Android Debug Bridge](https://github.com/baqwas/FtcRobotController/wiki/Android-Debug-Bridge)
* [scrcpy](https://github.com/baqwas/FtcRobotController/wiki/scrcpy)  
* [Camera Calibration](https://github.com/baqwas/FtcRobotController/wiki/Camera-Calibration)

Some OpModes for training:
* Basic
* Concept
* Control
* hello
* [Holonomic](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)
* IMU
* Robot
* Sensor
* Utility
* Vision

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
`}
```

The runOpMode() method will contain a while loop that continuously checks the current state and executes the corresponding code.

#### Code Snippet 

```
@Autonomous(name="DECODE Autonomous", group="Robot")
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
...
                    break;

                case SCORE_ARTIFACT:
...
                    break;
                
                case MOVE_TO_BASE:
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

