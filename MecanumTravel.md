This Java code is not a complete `OpMode`. It is a **utility class** named `MecanumTravel` designed to be used by other `OpMode`s for autonomous navigation. It encapsulates methods for **holonomic movement** and **PID-controlled rotations** using a Mecanum drive train and an IMU. As a utility class, it does not have a user interface and cannot be run directly from the Driver Station.

***

### Program Specifications

The `MecanumTravel` class provides a set of reusable functions for a robot with a **Mecanum drive train**.
* **Initialization (`init`):** The class is initialized with hardware references (motors and an IMU) from a parent `OpMode`, along with the crucial `TICKS_PER_INCH` constant, which must be calibrated for the specific robot.
* **PID Control:** The class uses two **PID (Proportional-Integral-Derivative) controllers**:
    * `pidDrive`: Used for **straight-line travel**. It continuously calculates a correction to keep the robot on a straight path, preventing drift.
    * `pidRotate`: Used for **precise rotations**. It monitors the robot's heading and adjusts motor power to reach a target angle without overshooting.
* **Movement Methods:** The class includes methods like `DeltaTravel` for moving a specific distance and `rotate` for turning a specified number of degrees. These methods handle the complex calculations required for a Mecanum drive train and use the PID controllers for accuracy. The `getAngle` method is a key component, as it processes the IMU's data to provide a continuous, cumulative heading value.
* **Functionality:**
    * `robotPower(double power)`: A basic utility to apply power to all motors and then stop them.
    * `DeltaTravel(double distance)`: Drives the robot forward until it has traveled the specified distance, using the `pidDrive` controller to maintain a straight line.
    * `rotate(int degrees, double power)`: Turns the robot a specified number of degrees using the `pidRotate` controller.

***

### User Interface Instructions

Since `MecanumTravel` is a **utility class** and not a runnable `OpMode`, it has **no direct user interface**. Its functionality is accessed and controlled by a separate `OpMode` that instantiates and calls its methods. Therefore, the user interface instructions are dependent on the `OpMode` that implements this class. The user would interact with the robot through that specific `OpMode`, which would then use the methods from `MecanumTravel` to execute commands.