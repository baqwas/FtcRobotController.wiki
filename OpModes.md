# Introduction  
Robots participating in [FIRST Tech Challenge](https://www.firstinspires.org/robotics/ftc/game-and-season), FTC, events rely on OpModes, Operational Modes, to control the operations of the robot. The code, written in [Blocks](https://ftc-docs.firstinspires.org/en/latest/programming_resources/blocks/Blocks-Tutorial.html) (_a la_ Scratch), [OnBot Java](https://ftc-docs.firstinspires.org/en/latest/programming_resources/onbot_java/OnBot-Java-Tutorial.html) or [Android Studio](https://ftc-docs.firstinspires.org/en/latest/programming_resources/android_studio_java/Android-Studio-Tutorial.html) Java, controls the actions of the robot during two distinct phases of a match - Autoonomous and Teleop.  
# OpMode Types
There are two types of OpModes:
* Linear OpMode:
  * Runs code sequentially, from start to stop
  * Suited for simple or pre-set tasks
  * The OpMode stops at the end of the code instructions
* Iterative OpMode:
  * Loops through a set of code indefinitely
  * Suited for teleop control, where the robot's actions are controlled by a driver using a gamepad
  * The OpMode stops when the driver selects the STOP button on the Driver Hub (or Station)
# Examples  
The evaluation OpModes in this repository have been adapted from the _Concept_ series of example code in the SDK folder, `/FtcRobotController/java/org.firstinspires.ftc.robotcontroller/external.samples/`. The grouping of the evaluation OpModes is ad-hoc, but not limited to the following sections under `/TeamCode/java/org.firstinspires.ftc.teamcode/`:
* Autonomous - basic starter seasonal code for the Autonomous period of a match
* Control - exercises to illustrate basic control algorithms
* Datalogger - some utilities to record run time data for analysis after the match
* Holonomic - exercises in holonomic movements of the robot
* HolonomicNon - exercises in non-holonomic movements of the robot
* MultiThread - some casual exercises on multi-threading for illustration only; not intended for use in matches
* Sensor - basic code that can be used in other OpModes when the robot is using the corresponding sensor
* Servo - exercises in servo operations that can be applied to appropriately configured robots
* Slide - a variation of control arm exercises for pick and place operations
* [Vision](https://github.com/baqwas/FtcRobotController/wiki/Vision) - code for using optical sensors such as webcams and HuskyLens

Most of these OpModes will require changes for use each season. The utilities and basic sensor tests will not change in principle unless a newer model of the corresponding sensor is installed that has different features. While these OpModes can be used for the testing of individual components, they are not intended to be representative of any full-fledged solution for the Autonomous and TeleOp periods. These OpModes, however, do provide a basic introduction to the operation of individual components in robots for FTC matches.

