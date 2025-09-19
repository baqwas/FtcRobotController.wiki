MecanumCentricField is designed for a robot with a Mecanum drive train and an IMU (Inertial Measurement Unit). It provides a field-centric control scheme where the robot's movement is always relative to the field's orientation, regardless of the robot's current heading. The program also logs telemetry data for debugging and analysis. 
## System Requirements 
* Robot Hardware: 
  * Control Hub: A REV Robotics Control Hub with a calibrated built-in IMU. 
  * Motors: Four DcMotorEx motors for a Mecanum drive train, labeled: 
    * motorLeftFront, 
    * motorLeftBack, 
    * motorRightFront, and 
    * motorRightBack. 
  * Sensors: An IMU on I2C bus 0. 
  * Input Devices: A single gamepad (gamepad1). 
* Software and Configuration: 
  * The robot configuration must match the hardware map specified in the code comments, mapping motor names to the correct Control Hub ports. 
  * The Datalog utility class is required for data logging. 
## Functionality 
* Initialization: 
  * The program waits for the IMU to calibrate. 
  * The four drive motors are initialized, their zero-power behavior is set to BRAKE, and they are configured to run without encoders. 
  * The right-side motors (motorRightFront and motorRightBack) are reversed to work correctly with the Mecanum drive configuration. 
* Field-Centric Control: 
  * The robot's forward/backward movement (axial) is controlled by the left stick Y-axis. 
  * The robot's sideways movement (lateral) is controlled by the left stick X-axis. 
  * The robot's rotation is controlled by the right stick X-axis. 
  * All movements are relative to the field's coordinate system, thanks to the IMU data. This means pushing the left stick "forward" will always move the robot away from the driver, regardless of which way the robot is currently facing. 
* Data Logging: 
  * The program continuously logs telemetry data to a file for offline analysis. 
    * Logged data includes: 
      * loop count, 
      * IMU angles (yaw, pitch, roll), 
      * gamepad input values, 
      * rotated vector values (rotX, rotY), and 
      * individual motor power levels. 
## User Interface Instructions 
* Getting Started 
  * Select OpMode: On the driver station, select the Mecanum: Centric Field OpMode from the list. 
  * Calibrate IMU: Wait for the OpMode to report "Calibrating..." on the telemetry. The program will automatically wait until the IMU is calibrated before proceeding. 
  * Wait for Start: 
    * The telemetry will show "Mode: Select Start" when the robot is ready. 
    * Press the START button on the driver station to begin the tele-op period.
* Gamepad Controls (Gamepad 1) 
  * Forward/Backward Movement: 
    * Use the left joystick's Y-axis. 
    * Pushing the stick forward moves the robot forward relative to the field, and pulling it back moves the robot backward.
  * Strafing (Sideways Movement): 
    * Use the left joystick's X-axis. 
    * Pushing the stick left moves the robot left relative to the field, and pushing it right moves it right.
  * Rotation:
    * Use the right joystick's X-axis. 
    * Pushing the stick right will cause the robot to rotate clockwise, and 
    * pushing it left will cause it to rotate counter-clockwise.

* Telemetry Display 
The driver station's telemetry will provide status messages:
  * "Mode: Calibrating...": Shown during the IMU calibration phase. 
  * "Mode: Select Start": Shown when the robot is ready to start. 
  * "Calibration status": Provides the status of the IMU calibration. 
  * "Mode: running": Shown after the OpMode has started. 

## Test Results 
| Test Case #  | Description | Gamepad | Inputs | Expected Result | Actual Result | Pass/Fail |	Notes |
|---|---|---|---|---|---|---|---|
| 1.1 | Forward | Left Stick Y-axis: -1.0 | Robot moves straight forward |
| 1.2 | Backward | Left Stick Y-axis: +1.0 | Robot moves straight backward |
| 1.3 | Strafe Right | Left Stick X-axis: -1.0  | Robot moves straight right |
| 1.4 | Strafe Left  | Left Stick X-axis: +1.0  | Robot moves straight left |
| 2.1 | Rotate clockwise | Right Stick X-axis: +1.0 | Robot rotates clockwise in place |
| 2.2 | Rotate counter-clockwise | Right Stick X-axis: -1.0 | Robot rotates counter-clockwise in place |
| 3.1 | Rotational stability (forward) | Left Stick Y-axis: -0.5 Right Stick X-axis: 0.0 | Robot moves forward without veering left or right |
| 3.2 | Rotational stability (strafe) | Left Stick Y-axis: +0.5 Right Stick X-axis: 0.0 | Robot moves sideways without rotating |
| 4.1 | IMU Drift Check | No inputs (joysticks centered) | Robot remains stationary; IMU angle should be stable | 

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)] 