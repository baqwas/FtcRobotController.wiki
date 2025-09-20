### Program Specifications

The `MecanumTravelPID` `OpMode` is a **teleoperated test program** designed to evaluate and tune the linear and rotational movements of a robot with a **Mecanum drive train**. It uses a **PID controller** to precisely manage two distinct control loops: one for **straight-line travel** and another for **accurate rotations**. The program is a test bench for validating hardware and software configurations. It integrates a `BNO055IMU` and motor encoders to provide real-time feedback for the PID calculations. The IMU's data (yaw, pitch, roll, gravity) and the robot's position are logged for later analysis, which is critical for fine-tuning the PID constants (`Kp`, `Ki`, `Kd`). 

The core functionalities include:
* **Initialization**: The `OpMode` initializes the four Mecanum motors, sets their zero-power behavior to **BRAKE**, and configures them to use encoders. It also initializes and calibrates the `BNO055IMU`, which is essential for accurate heading data.
* **PID-Controlled Straight Travel**: The program drives the robot a fixed distance of 24 inches. A `PIDController` for `pidDrive` uses the IMU's heading to calculate a **correction** value, ensuring the robot travels in a straight line without drifting.
* **PID-Controlled Rotations**: The program includes a `rotate` method that uses a separate `PIDController` for `pidRotate` to turn the robot a specified number of degrees. This method prevents overshooting the target angle by gradually reducing power as the robot approaches the target.
* **Data Logging**: The `Datalog` utility records extensive data points including IMU orientation, global angle, PID correction values, and individual motor powers. This data is critical for post-match analysis and tuning.

***

### User Interface Instructions

This is a **TeleOp** program, but its main purpose is for testing and debugging, so the user has limited direct control. The program executes a predefined sequence with the option for manual intervention via a gamepad.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `Mecanum: Travel PID` `OpMode`.
3.  Press **INIT** to initialize all robot hardware. The `telemetry` will display a message indicating that the IMU is calibrating.
4.  Wait for the IMU to finish calibrating. The `telemetry` will update with the calibration status and display the target encoder ticks for the linear travel.
5.  Press **PLAY** to begin the program.

#### During Execution
* The robot will automatically start driving forward for a distance of **24 inches**. It will use the IMU and PID controller to maintain a straight line.
* As the robot moves, the `telemetry` will display a stream of real-time data, including the **IMU heading**, **global angle**, **PID correction**, and **current encoder ticks** compared to the target ticks.
* **Gamepad Control:**
    * Pressing the **A/Cross** button on **Gamepad 1** will stop the robot and command it to perform a **-90 degree (right)** rotation. After the rotation, the program will terminate.
    * Pressing the **B/Circle** button on **Gamepad 1** will stop the robot and command it to perform a **+90 degree (left)** rotation. After the rotation, the program will terminate.
    * The program will stop automatically after traveling the full 24 inches.

#### Post-OpMode
* The program will either stop automatically after completing its task or when you press the **STOP** button on the Driver Hub.
* All logged data will be saved to a `.csv` file on the Robot Controller for later review. This data can be used to analyze the robot's performance and adjust the PID constants for more precise control.