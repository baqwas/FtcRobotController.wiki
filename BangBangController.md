### Program Specifications

This `BangBangController` `OpMode` is a **teleoperated program** designed to demonstrate a simple **bang-bang control system** for a motor, with an emphasis on **data logging**. The program's core function is to maintain a target velocity for a flywheel motor using a straightforward on/off control logic. It also uses a dedicated `Datalogger` utility to record key performance metrics, allowing teams to analyze the motor's behavior offline.

The program's key features include:
* **Bang-Bang Control Logic**: The code implements a basic feedback loop where the motor's power is either `1.0` (full power) or `0.0` (off). The motor is set to full power if its current velocity is below a `TARGET_VELOCITY`, and turned off once it meets or exceeds this target.
* **Velocity Control**: The program uses a `DcMotorEx` object and sets its `RUN_USING_ENCODER` mode. This configuration is essential for leveraging the motor's built-in encoder to measure and regulate its rotational speed.
* **Data Logging**: The `Datalogger` utility is integrated to capture critical data points in real time. This includes the motor's current velocity, the target velocity, the motor power being applied, and the status of the `OpMode`. This logged data can be exported and visualized in a spreadsheet program to analyze the flywheel's performance, such as its startup time, stability, and oscillation.
* **Telemetry**: The `OpMode` provides real-time `telemetry` on the Driver Hub to display the current status, the measured velocity, and the applied motor power, offering a live view of the control system in action.
* **Hardware Requirements**: The program requires a single `DcMotorEx` configured with the name `motorFlywheel`.

### User Interface Instructions

This `OpMode` is primarily for demonstration and data collection, so its user interface is simple and relies on the Driver Hub's display.

#### Pre-OpMode
1.  On the **Driver Hub**, navigate to the **TeleOp** tab.
2.  Select the `Bang-Bang Control` `OpMode`.
3.  Ensure your motor is connected and configured in the hardware map with the name `motorFlywheel`.
4.  Press **INIT** to initialize the motor and the data logger. The `telemetry` will confirm "Initialized" and display the `TARGET_VELOCITY`.
5.  Press **PLAY** to begin the program.

#### During Execution
* The program will immediately start the bang-bang control loop. You will hear the motor rapidly turn on and off as it attempts to maintain the `TARGET_VELOCITY`.
* The `telemetry` on the Driver Hub will continuously update, providing a live status:
    * **Status**: "Running (motor ON)" or "Running (motor OFF)" based on the control logic.
    * **Current Velocity**: The motor's actual speed in ticks per second.
    * **Motor Power**: The current power being applied to the motor (either `1.00` or `0.00`).
* The data is being logged to a file on the Robot Controller. This file will be named `FlywheelBangBang_Data.csv` or similar, and will contain a detailed timestamped record of the flywheel's performance.

#### Post-OpMode
* Press **STOP** to end the `OpMode`. The program will set the motor power to `0` and write a final line to the log file.
* To analyze the performance, retrieve the log file from the Robot Controller. The data can then be imported into a spreadsheet or data analysis tool to generate graphs and metrics about the bang-bang control's effectiveness.
* **** This graph shows the oscillatory nature of bang-bang control, with the motor's velocity fluctuating around the target setpoint. It provides a visual representation of why more advanced controllers, like PID, might be preferred for smoother performance.

<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>