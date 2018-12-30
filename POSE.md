# Summary
The Rover Pose Subsystem currently consists of the following sensors:
 * 2 Quadrature Encoders installed on the Front Left and Front Right Wheels
 * 2 9DOF IMU's installed on the Left and Right of the Rover

# Architecture
![](https://www.dropbox.com/s/6fulwagtlpl58q5/PoseModel.png?raw=1)

A multiple-stage Kalman filter will be developed to compute the Rover Pose.  2 IMU's are used to counter the effect of IMU Gyro bias when integrating the output of the IMU Rotation Rate sensor values.

[Pose Documentation](https://www.dropbox.com/s/bfxc9m92i24nuum/Pose.docx?dl=0)

# ToDo
1. Write software to read IMU data 
1. Write software to read Encoder data
1. Develop Octave software to compute Rover Pose
1. Port Octave software to a C/C++ code for integration on the Rover

# Reference