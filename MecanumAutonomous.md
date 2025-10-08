The **MecanumAutonomous** OpMode implements a sequential, closed-loop point-to-point navigation workflow using PID control with motor encoders for distance and the Universal IMU for heading. The core processing workflow is broken down into three main phases: Initialization, Execution (The Autonomous Sequence), and Closed-Loop Control (PID). 

### 1. Initialization Phase (initializeHardware()) 
This phase prepares the robot hardware and its coordinate system before the autonomous period starts. 
* **Motor Mapping & Configuration**: All four drive motors (_motorLeftFront, motorLeftBack, motorRightFront, motorRightBack_) are mapped from the hardwareMap. The direction of the left motors is reversed to ensure all wheels drive forward with a positive power. 
* **Encoder Reset**: `resetDriveEncoders()` is called to set the current motor encoder counts to zero. 
* **Run Mode**: Motors are set to `DcMotorEx.RunMode.RUN_USING_ENCODER`, enabling the SDK's built-in PID velocity control (though the autonomous code implements its own positional PID). 
* **IMU Initialization**: The Universal IMU (imu) is mapped. Crucially, the Control Hub's physical orientation (`RevHubOrientationOnRobot`) is defined (Logo Facing FORWARD, USB Facing UP). This step is vital as it tells the SDK how to translate the IMU's raw sensor data into the robot's coordinate system (_e.g._, ensuring Yaw is correctly reported as the robot turns). 
* **Yaw Reset**: `imu.resetYaw()` is called, setting the robot's current heading to 0∘. 
* **State Initialization**: The robot's estimated position variables (`robotX`, `robotY`, `robotHeading`) are set to (0.0,0.0,0.0∘). 
### 2. Execution Phase (runOpMode()) 
This phase defines the overall autonomous path using waypoints and runs the main movement logic. 
* **Waypoint Definition**: A sequence of destination points (Waypoint objects) is defined. Each waypoint includes target X, target Y, and the final target heading. 
  * _Example_: 
    * `firstTarget = new Waypoint(12, 0, 0)` instructs the robot to move 12 inches along the X-axis and end facing 0∘. 
* **Wait for Start**: The OpMode blocks until `waitForStart()` completes. 
* **Core Navigation Loop**: The program calls the main navigation function, `driveToWaypoint_IMU_Encoders(firstTarget)`. 
* **Crude Odometry Update**: After the movement function returns, the robot's estimated absolute position (`robotX`, `robotY`, `robotHeading`) is updated to match the target's coordinates. NOTE: This is a simplified method; a reliable autonomous robot would update these variables continuously using dedicated odometry wheels. 
### 3. Closed-Loop Control (PID Navigation) 
The `driveToWaypoint_IMU_Encoders` function is the control center, breaking down the movement into sequential, precise steps. 
#### A. Calculate Movement Targets 
* **Relative Error**: The function calculates the ΔX and ΔY needed by subtracting the current estimated position from the target position. 
* **Polar Conversion**: It uses hypot to find the total straight-line targetDistance and atan2 to find the field-centric angleToTarget required to face the waypoint. 
* **Turn Angle**: The required turnAngle is calculated as the difference between angleToTarget and the current IMU heading (`getHeading()`). 
#### B. Execute Sequential Movement (_Turn_ → _Drive_ → _Turn_) 
The robot executes movement sub-tasks sequentially: 
* **Initial Turn** (turnPID): If the turnAngle is greater than HEADING_TOLERANCE (2.0∘), the turnPID function is called to rotate the robot until it is facing the target point. 
* **Drive Straight** (driveStraightPID): If the targetDistance is greater than POSITION_TOLERANCE (1.0 inch), the driveStraightPID function moves the robot that distance while actively using the IMU to correct for drift. 
* **Final Turn** (turnPID): If the target waypoint requires a final heading different from the direction of travel, a final turn is executed to match the waypoint's orientation. 
### 4. PID Control Details 
#### 4.1. turnPID(double angleChange) 
This function blocks execution until the target heading is achieved: 
* **Sensor**: Reads current heading using IMU via **getHeading()**. 
* **Error**: Calculated as `Error=targetHeading−currentHeading` (normalized to ±180∘). 
* **Output**: Calculates power=K<sub>p</sub>​⋅Error+K<sub>i</sub>​⋅Integral+K<sub>d</sub>​⋅Derivative. 
* **Actuator**: Applies the calculated power as Yaw input to `moveRobot(0, 0, power)`. 
#### 4.2. driveStraightPID(double distance, double targetHeading)
This function blocks execution until the target distance is reached: 
* **Primary Sensor** (Distance): Reads distance traveled using motor encoder averages via `getDistanceTraveled()`. 
* **Secondary Sensor** (Correction): Reads current heading using IMU via `getHeading()`. 
* **Axial PID**: Calculates the axialPower needed based on the distance error (`targetDistance−currentDistance`). 
* **Yaw P-Control** (Correction): Calculates a yawCorrection power using simple P-control on the heading error (targetHeading−currentHeading). 
* **Actuator**: Applies both powers to `moveRobot(axialPower, 0, yawCorrection)`. This drives the robot forward/backward while using the IMU to steer it straight. 

```mermaid
graph TD
    A[Start OpMode] --> B{Call initializeHardware()};

    B --> C[Initialize Drive Motors: Map, Set Directions, Reset Encoders];
    C --> D[Initialize IMU: Map, Set Orientation, Reset Yaw to 0];
    D --> E[Set robotX=0, robotY=0, robotHeading=IMU_Reading];
    E --> F[Display "Hardware Initialized & IMU Calibrated"];
    F --> G[Wait For Start (waitForStart())];

    G --> H{OpMode Is Active?};
    H --> I[Define Waypoint 1 (e.g., Waypoint(12, 0, 0))];
    I --> J{Call driveToWaypoint_IMU_Encoders(Waypoint 1)};

    J --> K{driveToWaypoint_IMU_Encoders(target)};
    K --> K1[Calculate RelativeX, RelativeY = target - robot (X,Y)];
    K1 --> K2[Calculate targetDistance = hypot(relativeX, relativeY)];
    K2 --> K3[Calculate angleToTarget = atan2(relativeY, relativeX)];
    K3 --> K4[Calculate turnAngle = angleToTarget - getHeading()];

    K4 --> L{abs(turnAngle) > HEADING_TOLERANCE?};
    L -- Yes --> M{Call turnPID(turnAngle)};
    L -- No --> O{abs(targetDistance) > POSITION_TOLERANCE?};

    M --> M1[turnPID(angleChange)];
    M1 --> M2[Set targetHeading = getHeading() + angleChange];
    M2 --> M3{Loop: while opModeIsActive() & !timeout};
    M3 --> M4[Read currentHeading from IMU (getHeading())];
    M4 --> M5[Calculate error = targetHeading - currentHeading];
    M5 --> M6{abs(error) < HEADING_TOLERANCE & lastError < HEADING_TOLERANCE?};
    M6 -- Yes --> M7[Break Loop];
    M6 -- No --> M8[Calculate PID power];
    M8 --> M9[Clip power, apply min_move_power];
    M9 --> M10[Call moveRobot(0, 0, power)];
    M10 --> M11[Update telemetry, sleep(10)];
    M11 --> M3;
    M7 --> O;


    O --> P{Call driveStraightPID(targetDistance, angleToTarget)};
    O -- No --> S{abs(finalTurn) > HEADING_TOLERANCE?};

    P --> P1[driveStraightPID(distance, targetHeading)];
    P1 --> P2[resetDriveEncoders()];
    P2 --> P3{Loop: while opModeIsActive() & !timeout};
    P3 --> P4[Read currentDistance from Encoders (getDistanceTraveled())];
    P4 --> P5[Calculate driveError = distance - currentDistance];
    P5 --> P6{abs(driveError) < POSITION_TOLERANCE & lastError < POSITION_TOLERANCE?};
    P6 -- Yes --> P7[Break Loop];
    P6 -- No --> P8[Calculate Drive PID axialPower];
    P8 --> P9[Read currentHeading from IMU (getHeading())];
    P9 --> P10[Calculate Heading P-Correction yawCorrection];
    P10 --> P11[Clip axialPower, apply min_move_power];
    P11 --> P12[Call moveRobot(axialPower, 0, yawCorrection)];
    P12 --> P13[Update telemetry, sleep(10)];
    P13 --> P3;
    P7 --> S;

    S --> T{Call turnPID(finalTurn)};
    S -- No --> V[Call moveRobot(0,0,0) - Stop Robot];

    T --> M1;
    V --> W[Display "Waypoint Reached!", sleep(100)];
    W --> X[Update robotX, robotY, robotHeading for next Waypoint];
    X --> Y[Define Waypoint 2 (e.g., Waypoint(0, 24, 0))];
    Y --> Z{Call driveToWaypoint_IMU_Encoders(Waypoint 2)};
    Z --> K;

    H -- No --> AA[Stop OpMode];
```

<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>