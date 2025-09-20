## Program Specifications 

This Java class, **MecanumDrive**, provides the core functionality for controlling a robot equipped with a Mecanum wheel drive train. The class is designed to be integrated into a larger OpMode to handle all drive-related tasks. It utilizes four `DcMotorEx` objects, one for each wheel. The class sets the motor directions to ensure proper movement, configures them to run without encoders for direct power control, and sets their zero-power behavior to "BRAKE" to provide instant stopping. The key method, `setPower`, takes three inputs: _forward_, _strafe_, and _turn_, which allows the robot to drive in any direction or spin in place. The `stop()` method halts all motor movement by setting the power to zero. The `setRunMode()` and `setZeroPowerBehavior()` methods are utility functions for configuring the motors as a group. 
## User Interface Instructions 
The **MecanumDrive** class is intended for a driver-controlled TeleOp OpMode. It requires a standard gamepad or similar controller. Here are the instructions for controlling a robot using this class: 
### Basic Movement Controls 
* **Forward/Backward**: Use the left joystick's vertical (Y) axis to move the robot forward and backward. Push the stick up to go forward, and pull it down to go backward. 
* **Strafe**: Use the left joystick's horizontal (X) axis to move the robot left and right. Push the stick left to strafe left, and push it right to strafe right. 
* **Turning**: Use the right joystick's horizontal (X) axis to make the robot turn. Push the stick left to turn counter-clockwise, and push it right to turn clockwise.

### Combining Movements 
The core benefit of Mecanum wheels is the ability to combine these movements simultaneously.
* To move diagonally, simply push the left joystick to a diagonal position (e.g., up and right). 
* To turn while driving, use both joysticks at the same time (e.g., push the left joystick up for forward movement and the right joystick to the side for turning).

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>