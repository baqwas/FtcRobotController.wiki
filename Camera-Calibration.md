There are three phases in camera calibration:
* acquisition of test images
* computation of camera parameters
* validation of calibration coefficients  
# Acquisition of test images
Two cameras were used for this exercise:  
* MOKOSE UC40M
* Tello EDU - not for use in FTC projects
## MOKOSE UC40M Camera  
This [camera](https://www.mokose.com/products/mokose-4k-ultra-hd-webcam-live-streaming-usb-manual-focus-for-desktop-and-laptop-uvc-free-drive-video-calling-computer-camera-built-in-microphone) fits neatly into the goBILDA U-channels. By mounting it in this manner, the camera does not suffer from yaw movements ensuing from inadvertent physical collision with other field objects. Naturally, by not being aligned to the center line of the robot, one has to apply displacement factors in X and Y coordinate values when using tracking. The standard camera, Sony imx274 CMOS image sensor, has a 2.5 mm lens with a 94° field of view.  
## UtilityCameraFrameCapture
UtilityCameraFrameCapture is a sample OpMode in the FTC RobotController SDK. A base resolution of 64x480 pixels is set to capture a representative set of checkerboard images. 
### Checkerboard
The checkerboard is not included in the SDK. There are two options for the checkerboard:
* Buy a commercial version
* Design and print your own  
The exercises described in this section were performed with a custom checkerboard drafted using Inkscape and then printed on a large format printer at a service bureau.  
### Parameter calculations  
There are two methods to calculate the camera parameters:
* [Zephyr 3D](https://www.3dflow.net/zephyr-doc/en/CameraCalibrationManager.html) - a Windows only solution that has a FREE (_mercifully_) option for camera calibration
* [OpenCV](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) - Python and C++ source code for custom calculations

The captured images must be transferred from the Robot Controller Hub to the platform where the calibration calculations will be performed.

# Validation of calibration coefficients



# Tello EDU Drone  
The checkerboard images are at "../test/calibrate/checkerboard*.jpg"  
Camera matrix:
```math
\begin{bmatrix}
1.97198143e+03 & 0.00000000e+00 & 1.94128276e+03 \\
0.00000000e+00 & 1.96737915e+03 & 1.01721734e+03 \\
0.00000000e+00 & 0.00000000e+00 & 1.00000000e+00 
\end{bmatrix}
```

Distortion coefficients:  
```math
\begin{bmatrix}
0.00881153 & 0.12084277 & 0.00244684 & 0.00364294 & -0.3075649 
\end{bmatrix}
```
Camera matrix:  
```math
\begin{bmatrix}
1.98321633e+03 & 0.00000000e+00 & 1.94526305e+03 \\
0.00000000e+00 & 1.98011838e+03 & 1.04636524e+03 \\
0.00000000e+00 & 0.00000000e+00 & 1.00000000e+00 
\end{bmatrix}
```
Distortion coefficients:  
```math
\begin{bmatrix}
-0.01658527 & 0.25256134 & 0.00736687 & 0.00374866 & -0.47881491
\end{bmatrix}
```
Camera matrix:  
```math
\begin{bmatrix}
1.98359338e+03 & 0.00000000e+00 & 1.94538620e+03 \\
0.00000000e+00 & 1.98059402e+03 & 1.04696574e+03 \\
0.00000000e+00 & 0.00000000e+00 & 1.00000000e+00
\end{bmatrix}
```
Distortion coefficients:
```math
\begin{bmatrix}
-0.01681383 & 0.25496177 & 0.00746352 & 0.0037108 & -0.48108319
\end{bmatrix}
```
We will use OpenCV examples to calibrate the camera. The basic principles for the calibration are outlined at the following page. This tutorial will skip the discussion on the underlying principles since you can do a better reading it than I can in explaining it. We need to determine two sets of calibration parameters:  
* The distortion coefficients and
* The camera matrix

The first step in calibrating the camera to derive the parameters is to prepare a test pattern. The most popular test pattern is the checkerboard grid of black and white squares. The calculations locate the inner squares of the grid and, as you will see in this video later, identify the corners of the inner squares with colored dots and lines.

The recommended minimum number of test images for a basic calibration exercise is ten images. OpenCV 

There are two types of data estimated from processing the test images:  
* image points consisting of 2D data
* object points consisting of 3D data

We will perform the basic calibration of the camera using the example code from the OpenCV site. This calibration will be performed with two datasets:  
* The test images from OpenCV
* The images captured by the user from the camera under calibration

The first part of the sample code initializes the runtime parameters:
* Rows and columns data the grid pattern
* The folder where the test images reside

The code then iterates through each image for the following information:  
* The corners of each inner square in the test image
* image points consisting of 2D data
* object points consisting of 3D data

Then the corners are drawn on the current image and displayed to the user.

After completing this analysis for the all the test images, the code uses OpenCV method called **calibrateCamera** to obtain the values for:
* Camera Matrix
* Distortion Coefficients

In this demonstration the calibration will be performed with the OpenCV test images and the User captured checkerboard images.

('../opencv4/samples/data/left*.jpg')  
Camera matrix:  
```math
\begin{bmatrix}
532.83344642 &  0. & 342.13424015 \\
0. & 532.92467077 & 234.49668472 \\
0. & 0. & 1.  
\end{bmatrix}
```
Distortion coefficients:  
```math
\begin{bmatrix}
-2.79227440e-01 & 2.01014057e-02 & 1.24029723e-03 & 8.09936430e-06 & 1.53640938e-01
\end{bmatrix}
```
Corners:  
```math
\begin{bmatrix}
497.8023 & 374.59332 \\
449.85168 & 357.67264 \\
\end{bmatrix}
```
ravel()  
```math
\begin{bmatrix}
497.8023 & 374.59332
\end{bmatrix}
```
corner  
```math
\begin{bmatrix}
497.8023 & 374.59332
\end{bmatrix}
```
tuple  
(355.2495, 323.1341)