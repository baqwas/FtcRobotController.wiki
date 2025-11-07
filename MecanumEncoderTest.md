# Mecanum Encoder Test 
    Query successful

That's an excellent utility OpMode for diagnosing drivetrain issues! Here is the user documentation for running the MecanumEncoderTest.java OpMode, which will help you quickly verify motor direction and encoder function for your four drive motors.

⚙️ Mecanum Encoder Test OpMode Documentation

This OpMode, titled Mecanum Encoder Test, is designed to isolate and test the direction and encoder function of each motor in a Mecanum drive train using the Gamepad's D-Pad.

1. 📋 Prerequisites and Setup

Before running the OpMode, ensure your hardware is configured correctly in the FTC Robot Controller app.

    Motor Configuration: All four drive motors must be named exactly as follows in the hardware configuration:

        motorLeftFront

        motorRightFront

        motorLeftBack

        motorRightBack

    Code-Based Direction Setting: The current code is set up with an assumption that the first two motors in the array (motorLeftFront and motorRightFront) need to be reversed to account for typical Mecanum wheel orientation on the robot.

        Index 0 (motorLeftFront): Set to REVERSE

        Index 1 (motorRightFront): Set to REVERSE

        Index 2 (motorLeftBack): Set to FORWARD

        Index 3 (motorRightBack): Set to FORWARD

2. 🎮 OpMode Execution and Controls

    Select the OpMode: On the Driver Station, select Mecanum Encoder Test from the TeleOp menu.

    Initialize: Press the INIT button. Telemetry should show "Initialization Complete."

    Start: Press the START button. The motors should initially be stopped.

    Select a Motor: Use Gamepad 1's D-Pad to select the motor you wish to test.

        D-Pad UP: Selects Left-Front (motorLeftFront)

        D-Pad RIGHT: Selects Right-Front (motorRightFront)

        D-Pad LEFT: Selects Left-Back (motorLeftBack)

        D-Pad DOWN: Selects Right-Back (motorRightBack)

When a motor is selected, it will immediately begin spinning slowly at a fixed power of 0.25.
3. 🔍 Telemetry Analysis

The OpMode continuously updates the Driver Station telemetry to help you diagnose the selected motor. Pay close attention to the "Direction Status".
<html><head></head><body>
Telemetry Field | Description
-- | --
Current Motor | Shows the name of the motor currently being run and tested.
Motor Power | Displays the constant power level used for testing (0.25).
Encoder Ticks | The crucial value; this is the current raw position count from the encoder.
Direction Status | The result of the automated check, which confirms both encoder function and direction.

</body></html>
Interpreting the Direction Status

The OpMode automatically checks if the positive power command results in an increasing encoder count.
<html><head></head><body>
Status Message | Meaning | Action Required
-- | -- | --
✅ Ticks are INCREASING (Correct) | The motor is running, the encoder is functional, and the motor's assigned direction (FORWARD or REVERSE) is correct for this test. | None. The motor is configured correctly.
❌ Ticks are DECREASING (REVERSED) | The motor is running and the encoder is functional, but a positive power results in a negative tick change. The motor's direction needs to be flipped. | CHANGE the motor's direction (in the code or config) to the opposite of what is currently set.
⚠️ Ticks not moving | The motor is running, but the encoder count is not changing significantly (less than 50 ticks after several seconds). This suggests a hardware issue. | Troubleshoot: Check the encoder cable connection, try a different port on the Control Hub, or test a different motor.

</body></html>
<html><head></head><body>
Status Message | Meaning | Action Required
-- | -- | --
✅ Ticks are INCREASING (Correct) | The motor is running, the encoder is functional, and the motor's assigned direction (FORWARD or REVERSE) is correct for this test. | None. The motor is configured correctly.
❌ Ticks are DECREASING (REVERSED) | The motor is running and the encoder is functional, but a positive power results in a negative tick change. The motor's direction needs to be flipped. | CHANGE the motor's direction (in the code or config) to the opposite of what is currently set.
⚠️ Ticks not moving | The motor is running, but the encoder count is not changing significantly (less than 50 ticks after several seconds). This suggests a hardware issue. | Troubleshoot: Check the encoder cable connection, try a different port on the Control Hub, or test a different motor.

</body></html>
4. 📝 Troubleshooting Motor Direction

If a motor returns the ❌ REVERSED status, you must flip its set direction in the init() method of the OpMode to ensure your autonomous movement commands work correctly.

Locate the following section in the code:
```
// 2. Configure all motors
for (int i = 0; i < allMotors.length; i++) {
    DcMotorEx motor = allMotors[i];
    // ...
    // Check the index to set the direction
    if (i == 0 || i == 1) {
        // Set REVERSE direction for the first two motors (index 0 and 1)
        motor.setDirection(DcMotorEx.Direction.REVERSE);
    } else {
        // Set FORWARD direction for all other motors
        motor.setDirection(DcMotorEx.Direction.FORWARD);
    }
    // ...
}
```
To fix a mismatch:

    Identify the index of the motor that failed (e.g., if motorLeftBack failed, its index is 2).

    Adjust the if statement logic to include or exclude that index from the REVERSE setting, ensuring you maintain the correct setting for all four motors.

This test allows for quick, isolated validation, which is the foundation for reliable autonomous movement.
