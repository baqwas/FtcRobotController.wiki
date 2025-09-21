### Program Specifications

This Java code defines a **reusable `PIDController` class**, a standard control algorithm used to regulate a system. A PID controller works by calculating an **error value** as the difference between a desired setpoint and a measured input, then applying a correction based on three terms:

* **Proportional (P)**: A correction proportional to the current error.
* **Integral (I)**: A correction based on the accumulation of past errors, helping to eliminate steady-state error.
* **Derivative (D)**: A correction based on the rate of change of the error, which helps dampen oscillations and improves stability.



The class is designed to be a versatile component that can be integrated into various robot control systems. Its key features include:

* **Configurability**: A user can set the `P`, `I`, and `D` gains, as well as the input and output ranges, to tune the controller for different applications (e.g., motor speed control, robot heading, or arm position).
* **Continuous Input Handling**: An optional continuous mode (`setContinuous()`) is available for applications where the input wraps around, such as an absolute angle sensor.
* **Performance Monitoring**: The class provides methods to check if the control loop is "on target" (`onTarget()`) within a specified tolerance, which is useful for creating robust autonomous routines.
* **Manual Control**: The controller can be enabled or disabled (`enable()`, `disable()`) and reset (`reset()`), allowing for flexible control within a larger program.
* **Input and Output Limiting**: The controller automatically clips the input and output values to their respective defined ranges, preventing mechanical or logical errors.

Since this is a foundational control class and not a complete `OpMode`, it does not have a direct user interface of its own. It is a **backend component** that provides functionality to other programs, such as the `MecanumTravelPID` `OpMode` or other vision-based navigation programs.

***

### User Interface Instructions

The `PIDController` class itself does not have a user interface. Instead, its functionality is **exposed through an `OpMode` that incorporates it**. The user interacts with the `OpMode`, not the class directly. To use the `PIDController`, a developer must instantiate it within an `OpMode` and integrate its methods into the main control loop.

For example, in an `OpMode` that uses this class for motor control, the user interface would be:

#### Via an `OpMode`
1.  **Driver Hub Telemetry**: The `OpMode` that uses the `PIDController` would likely display key metrics on the Driver Hub's `telemetry`, such as:
    * The current **setpoint**.
    * The current **input** (e.g., motor encoder ticks, sensor value).
    * The calculated **error**.
    * The `PID` output (the motor power to be applied).
    * The **"on target" status**.
2.  **Gamepad Controls**: The `OpMode` could map gamepad buttons to change the `PIDController`'s setpoint, enable/disable the controller, or select different operational modes. For instance, pressing a button could tell the robot to rotate to a specific angle, at which point the `PIDController` would take over.
3.  **Code-Level Tuning**: The primary "user interface" for tuning the PID controller's performance is the `OpMode`'s source code itself. A developer would adjust the `P`, `I`, and `D` constants and then rerun the program to observe the changes in robot behavior. This iterative tuning process is a fundamental part of using a `PIDController`.

<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>