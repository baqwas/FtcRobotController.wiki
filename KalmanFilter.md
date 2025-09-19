This code provides a Kalman Filter implementation, which is a mathematical algorithm used to estimate the state of a system from a series of noisy measurements. It is a foundational component for advanced robotics tasks like sensor fusion, specifically for combining data from multiple sensors (like encoders and IMUs) to produce a more accurate estimate of a robot's position and orientation. 
##  Program Specifications
* **Program Name**: Kalman Filter 
* **Purpose**: To provide a robust algorithm for sensor fusion, combining data from various sensors to generate a highly accurate and low-noise estimate of a robot's state. The state vector is defined as [x, y, heading, dx, dy, d_heading], which represents the robot's 2D position, heading, and their respective velocities. 
* **Methodology**: The Kalman Filter operates in a continuous predict-update cycle.
  * _Predict Step_: It uses a motion model (F matrix) and control inputs (u vector) to predict the robot's future state and the uncertainty of that prediction (P matrix). 
  * _Update Step_: It uses real-world sensor measurements (z vector) to correct the predicted state, reducing the uncertainty. The H matrix maps the estimated state to the measurement space, and the R matrix accounts for sensor noise. 
* **Core Components**: The class is built around key matrices that define the system dynamics and noise characteristics: 
  * **F** (_State Transition Matrix_): Describes how the state evolves over time. 
  * **B** (_Control Input Matrix_): Relates control inputs (e.g., motor powers) to state changes. 
  * **Q** (_Process Noise Covariance_): Models the uncertainty in the system's dynamics. 
  * **H** (_Observation Matrix_): Relates the state vector to the measurement vector. 
  * **R** (_Measurement Noise Covariance_): Models the uncertainty (noise) of the sensors. 
* **Dependencies**: This class is a utility class and must be integrated into a larger OpMode. It requires a method to get control inputs (u) and sensor measurements (z) from the robot hardware. It also relies on a Matrix class to perform the necessary mathematical operations. 
## User Interface Instructions 
This program is a back-end component and does not have a direct user interface on the robot controller's Driver Station. There are no buttons to press or settings to adjust for this specific class. 
The user-facing experience would be part of the larger MecanumSensorFusion OpMode that utilizes this filter. The OpMode might display telemetry on the Driver Station to show the estimated state (e.g., telemetry.addData("X", kalmanFilter.getEstimatedState()[0])), but the filter itself operates autonomously without direct user input. The user would only interact with the robot's drive controls, with the Kalman Filter running in the background to improve the accuracy of odometry and navigation. 
the following Kalman equations are used for the predict and update steps.

## Prediction Equations

These equations project the state and its uncertainty forward in time. 

    Predicted State Estimate: 
$$
    x^k​=Fx^k−1​+Buk​
$$

    Predicted Estimate Covariance: 
$$
    Pk​=FPk−1​FT+Q
$$

## Update Equations

These equations correct the predicted estimates using new measurements.

    Innovation (Residual):
$$
    y~​k​=zk​−Hx^k​
$$
    Innovation Covariance:
    Sk​=HPk​HT+R

    Kalman Gain:
    Kk​=Pk​HTSk−1​

    Updated State Estimate:
    x^k′​=x^k​+Kk​y~​k​

    Updated Estimate Covariance:
    Pk′​=(I−Kk​H)Pk​

Glossary of Variables

    $ \hat{x}_{k} $: The estimated state vector at time k.

    $ u_{k} $: The control input vector at time k.

    $ P_{k} $: The a priori estimate covariance matrix at time k.

    $ z_{k} $: The measurement vector at time k.

    $ F $: The state transition model matrix.

    $ B $: The control input model matrix.

    $ Q $: The process noise covariance matrix.

    $ H $: The observation model matrix.

    $ R $: The measurement noise covariance matrix.

    $ S_{k} $: The innovation covariance matrix.

    $ K_{k} $: The Kalman gain matrix.

    $ I $: The identity matrix.