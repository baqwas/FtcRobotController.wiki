## User Instructions 
* **Initial Robot and Field Setup**
This OpMode relies on precise distance sensing via an AprilTag, so accurate setup is crucial. 
* **Robot Configuration**: Ensure your robot configuration file has the following items named exactly as specified:
    * `DcMotorEx` for the launcher: `launcher_motor`
    * `Servo` for the gate/trigger: `launcher_gate_servo`
    * `Webcam` name (used for AprilTag detection): `Webcam 1` (or change the name in the `initializeVision()` method if your webcam is named differently). 
* **Target Setup**: 
  * Place a Target AprilTag ID 20 (the designated goal tag) directly in front of your launcher. 
  * Measure and record the exact height of the tag's center relative to the ground. 
  * Ensure the tag is flat, well-lit, and perpendicular to the expected firing trajectory. 
* **Data Logging Permission**: On the Robot Controller phone, ensure the FTC app has **storage permissions** enabled. The OpMode will save the data to the `/FIRST/data/` folder on the robot controller.

### OpMode Execution 
* **Select the OpMode**: On the Driver Station, select the OpMode named _Launcher Data Collector_ (Group: Test). 
* **Initialize**: Press **INIT** on the Driver Station.
* **Start**: Press **START** to begin the data collection loop. The `DataLogger` will open the CSV file, and the telemetry will update.

3. Data Collection Procedure (Gamepad 1)

The OpMode operates using a state machine controlled by Gamepad 1. The telemetry will guide you through the current state. 

| Action | Button | Function | 
|--------|--------|----------| 
| **Adjust Velocity (Fine)** | **D-Pad Up/Down** | Changes the Target Velocity by **± 5 ticks/s**. | 
| **Adjust Velocity (Coarse)** | **Bumpers (L/R)** | Changes the Target Velocity by **± 50 ticks/s**. |
| **START LAUNCH** | **B** | Transitions from `IDLE` to `SPINNING_UP`. | 
| **FIRE** | **B** (Press again) | After the motor spins up for at least 1 second, press **B** again to trigger the `FIRING` sequence. |
| **LOG SUCCESS** | **A** | Marks the shot as a **SUCCESS (1)**, logs the data (Velocity, Range, Voltage), and resets for the next run. | 
| **LOG FAILURE** | **X** | Marks the shot as a **FAILURE (0)**, logs the data, and resets for the next run. | 
| **EXIT OpMode** | **Y** | Gracefully stops the OpMode and closes the data log file. Always use **Y** to prevent data corruption. | 

### Interpreting Telemetry
The Driver Station telemetry provides live feedback: 
* **Target Vel**: The desired speed of the launcher motor 
* **Current Vel**: The actual speed of the launcher motor (should match Target Vel closely due to PIDF) 
* **Tag Range**: The distance detected by the camera to AprilTag ID 20 (Target Goal). This is the distance that will be logged 
* **Battery Voltage**: The current voltage, which is logged to account for battery sag impacting performance 
* **SCORE INPUT**: Will prompt you to press **A** or **X** after a shot is fired

### Retrieving the Data Log 
The data will be saved as a CSV file in the following location on your Robot Controller phone:

```
/FIRST/data/LauncherDataLog_[timestamp].csv
```
* Stop the OpMode using Gamepad Y or the Stop button 
* Connect your Robot Controller phone to a computer or use a file manager app 
* Navigate to the FIRST/data directory 
* Transfer the CSV file to your computer for analysis (e.g., in a spreadsheet program) 
* Append the model number of launcher motor for reference purposes
  * Plan for the future when you will have the option to evaluate the performance of different motors
  * While the data column for the motor will be constant, when the opportunity arises to compare different motors, you will be prepared


<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>