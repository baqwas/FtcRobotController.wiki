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

```mermaid
graph TD
    subgraph Initialization & Setup
        A["Call: new PIDController(Kp, Ki, Kd)] --> B[Set m_P, m_I, m_D"];
        B --> C["m_prevError=0, m_totalError=0, m_enabled=false, etc."];
        C --> D{"setInputRange(min, max)"};
        D --> E{"setOutputRange(min, max)"};
        E --> F{"setSetpoint(value)"};
    end

subgraph Core Execution Loop
    G{"performPID() OR performPID(input)"} --> H["setInput(input) if provided"];
    H --> I["calculate()"];

    subgraph calculate Logic
        I --> I1{"Controller Enabled? (m_enabled)"};
        I1 -- No --> I12["Exit calculate(), m_result remains unchanged"];
        I1 -- Yes --> I2["m_error = m_setpoint - m_input"];

        I2 --> I3{"Continuous Mode?"};
        I3 -- Yes --> I4["Adjust m_error for wrap-around (shortest route)"];
        I3 -- No --> I5;

        I4 --> I5["Check Integrator Windup Conditions"];
        I5 --> I6{"m_totalError + m_error| * m_I within m_minimumOutput / m_maximumOutput bounds?"};

        I6 -- Yes --> I7["Integrate: m_totalError += m_error"];
        I6 -- No --> I8["Skip Integration (Anti-Windup)"];

        I7 --> I9;
        I8 --> I9["m_result = (P*error) + (I*totalError) + (D*(error - prevError))"];

        I9 --> I10["m_prevError = m_error"];

        I10 --> I11["Output Bounds?"];
        I11 --> I13{"m_result| > m_maximumOutput OR < m_minimumOutput?"};
        I13 -- Yes --> I14["Clip m_result to bounds, preserving sign"];
        I13 -- No --> I15["m_result is final PID output"];
        I14 --> I15;

        I15 --> I12;
        end
    I12 --> J["Return m_result"];
    end

    subgraph Status and Control
        K{"Call: enable()"} --> K1["m_enabled = true"];
        L{"Call: disable()"} --> L1["m_enabled = false"];
        M{"Call: reset()"} --> M1["disable(), m_prevError=0, m_totalError=0, m_result=0"];
        N{"Call: onTarget()"} --> N1["Return (abs(m_error) < tolerance * input_range)"];
    end

    G --> K;
    G --> L;
    G --> M;
    G --> N;
```
<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>