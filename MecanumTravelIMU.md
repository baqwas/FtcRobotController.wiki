### Program Specifications

The `MecanumTravelIMU` `OpMode` is a **diagnostic and test program** designed to evaluate the **precision and accuracy of a Mecanum drivetrain's linear travel**. It leverages an **Inertial Measurement Unit (IMU)** to provide a correction for the robot's heading, ensuring it travels in a straight line. The program also incorporates encoder feedback from the motors to calculate positional error, combining both sensor inputs for better accuracy.

The `OpMode` is a **TeleOp** program, but its primary function is automated linear travel. The core of the program is the `LinearTravel` method, which drives the robot forward a specified distance. As the robot moves, it uses the IMU and motor encoders to calculate a **correction** value, which is then applied to the motor powers to counteract any drift or deviation from a straight path. This sophisticated control loop helps a team fine-tune its robot's autonomous performance. The program also logs extensive data, including IMU readings, encoder ticks, and motor powers, which is invaluable for debugging and tuning the control loop.

---

### User Interface Instructions

This `OpMode` is a specialized test program that requires minimal user interaction. The robot's actions are pre-programmed and executed automatically.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `Mecanum: Travel IMU` `OpMode` from the list.
3.  Press **INIT** to initialize all robot hardware.
4.  The `telemetry` will display "Mode: Calibrating..." while the IMU performs its self-calibration. Wait for this to complete. The calibration status will then be displayed.
5.  Wait for the match to begin and the field to be in an autonomous or TeleOp state.
6.  Press the **START** button to begin the program.

#### During Execution
* The robot will automatically begin its test sequence, driving forward in a series of predefined linear movements.
* For each movement, the `telemetry` on the Driver Station will display **real-time data** including:
    * The IMU's heading.
    * The calculated **correction** value.
    * The current encoder ticks and the target ticks for the current movement.
    * The current motor power.
* The robot will drive a specified distance, stop, pause, and then repeat the process with an increasing distance.
* At any point, a driver can press the **A/Cross** or **B/Circle** buttons on **Gamepad 1** to make the robot perform a 90-degree turn (right for A, left for B). After turning, it will continue with its next programmed linear movement.

#### Post-OpMode
* The program will run its full test sequence and then stop automatically, or you can press the **STOP** button on the Driver Hub at any time to halt the program.
* All data logged during the run will be saved to a `.csv` file on the Robot Controller for later analysis and tuning.