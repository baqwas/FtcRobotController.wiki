# Introduction  
Robots participating in [FIRST Tech Challenge](https://www.firstinspires.org/robotics/ftc/game-and-season), FTC, events rely on OpModes, Operational Modes, to control the operations of the robot. The code, written in [Blocks](https://ftc-docs.firstinspires.org/en/latest/programming_resources/blocks/Blocks-Tutorial.html) (_a la_ Scratch), [OnBot Java](https://ftc-docs.firstinspires.org/en/latest/programming_resources/onbot_java/OnBot-Java-Tutorial.html) or [Android Studio](https://ftc-docs.firstinspires.org/en/latest/programming_resources/android_studio_java/Android-Studio-Tutorial.html) Java, control the actions of the robot during two distinct phases of a match - Autoonomous and Teleop.  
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
