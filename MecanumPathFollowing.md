### Program Specifications

This `MecanumPathFollowing` `OpMode` is a fully autonomous program for a robot with a **Mecanum wheel drive train**. It combines **odometry**, **computer vision**, and a **path-planning algorithm** to navigate a dynamic environment with obstacles. The program's core functionality is a closed-loop system that continuously re-evaluates the robot's path to an end goal.

The program uses three unpowered odometry wheels for precise localization. A webcam running an `OpenCV` pipeline (`PurpleGreenDetector`) is used to detect obstacles, which are then mapped onto a virtual grid (`GridManager`). The `MecanumPathPlanner` class uses an algorithm (likely **A* or Dijkstra's**) to find the shortest, unobstructed path from the robot's current location to a predefined target destination. The program's control loop repeatedly: 
1. updates the robot's position using odometry, 
2. scans the environment with the camera to identify new obstacles, 
3. recalculates the optimal path, and 
4. drives to the next waypoint on that new path. This dynamic approach allows the robot to **avoid obstacles in real-time** and reach its destination even if the environment changes. The program also includes a **data logger** to record key metrics like position and motor power for post-match analysis. 

***

### User Interface Instructions

This is a completely **autonomous** `OpMode` with no user control after initiation. The user interacts with the program through the `Driver Hub` before and after its execution.

#### Pre-OpMode
1.  On the **Driver Hub**, select the **Autonomous** tab.
2.  Choose the `Mecanum: Dynamic Path Following` `OpMode`.
3.  Press **INIT** to initialize all hardware, including the motors, odometry encoders, and the webcam.
4.  Confirm that the `telemetry` on the Driver Hub displays "_Hardware Initialized. Waiting for start._"
5.  Wait for the match to start and the autonomous period to begin.
6.  Press the **START** button to begin the program.

#### During Execution
* The robot will begin moving and will adjust its path dynamically as it detects obstacles.
* You can monitor the robot's progress and the program's state via the `telemetry` display, which provides real-time updates on:
    * The program's status (e.g., "_Detecting obstacles..._", "_Finding new path..._")
    * The number of obstacles detected by the vision system.
    * The next waypoint the robot is driving toward.
* No user input is required or accepted during this phase.

#### Post-OpMode
* The robot will stop automatically once it has reached its target destination. The `telemetry` will display "_Path complete! OpMode finished._"
* The program will also stop if it cannot find a valid path to the destination, and it will log an error message.
* You can press the **STOP** button on the Driver Hub at any time to end the program.
* The collected telemetry data will be saved to a file on the Robot Controller for later review.

<[prev](https://github.com/baqwas/FtcRobotController/wiki/Holonomic)> <[home](https://github.com/baqwas/FtcRobotController/wiki)>