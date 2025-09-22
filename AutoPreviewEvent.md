Overview

This document provides user instructions for the AutoPreviewEvent OpMode. This autonomous program is designed to be run from the Driver Hub during the pre-match INIT phase. It allows the driver to select the Alliance color (Red or Blue) and the Starting Position (POS1, POS2, or POS3) before the autonomous period begins. This ensures a single OpMode can be used for all possible starting configurations.
Pre-Match Setup

    Select the OpMode: On the Driver Hub, select the AutoPreviewEvent OpMode from the list. The OpMode is in the Match group and has a pre-selected TeleOp called PreviewEventTeleOp.

    Power On Robot: Ensure the robot is powered on and properly connected.

    Press INIT: Press the INIT button on the Driver Hub. The OpMode will initialize and display the "Ready for Selection" status.

User Interface Guide on the Driver Hub

After pressing INIT, the Driver Hub will display important telemetry that guides your selections. The program will wait for your input until the START button is pressed.

    Status: The top line of telemetry will initially read "Ready for Selection".

    Alliance Selection:

        To select the Blue Alliance, press the B button on Gamepad 1.

        To select the Red Alliance, press the X button on Gamepad 1.

    Position Selection:

        To select Position 1, press the D-pad Up on Gamepad 1.

        To select Position 2, press the D-pad Right on Gamepad 1.

        To select Position 3, press the D-pad Down on Gamepad 1.

Example Telemetry

The Driver Hub telemetry will dynamically update as you make your selections. For example, if you have selected the Blue Alliance and Position 2, the display will show:

    Current Selection: Alliance: BLUE, Position: POS2

This provides a visual confirmation of your choices before the match begins.
Running the Autonomous Routine

    Confirm Selections: Verify that the Current Selection telemetry on the Driver Hub correctly reflects your chosen alliance and position.

    Press START: Once you are ready and the field is clear, press the START button.

    Execution: The OpMode will then begin its autonomous routine. The telemetry will update to "Executing Autonomous Routine" and show your final selected path. The program will proceed through its defined Finite State Machine (FSM), displaying the name of the current state on the Driver Hub (e.g., SCAN_OBELISK, LAUNCH, DRIVING_AWAY_FROM_GOAL).

Operational Notes

    Hardware Mapping: Ensure your robot's hardware configuration matches the code's motor names: motorLeftFront, motorLeftBack, motorRightFront, and motorRightBack.

    FSM States: The autonomous routine will transition through the following states: SCAN_OBELISK, SCAN_GOAL, LAUNCH, WAIT_FOR_LAUNCH, DRIVING_AWAY_FROM_GOAL, ROTATING, DRIVING_OFF_LINE, and COMPLETE. The program will show you which state it is in.

    Stopping the OpMode: The program can be stopped at any time by pressing the STOP button on the Driver Hub.