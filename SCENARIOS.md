# Summary
The ICARUS Software is designed to be as easy to use as possible.  As such, various Scenario's are available.  By simply changing the name of the ActiveScenario file, different development scenario's are loaded onto the Scout, such as:
 * Remote Control: Basic Remote Control of the Scout.  The DriverStation Joystick controls the actuators on the Scout (Drive Motros, Bucket, and Camera Pan/Tilt).
 * Image Classifer: While driving the Scout around, the Pi Camera will attempt to use the google TensorFlow NN to classify objects in the image it sees and speak out loud the object it found.
 * ...

Ideally, the scenario that would be used in a general case would be "Scout_App", which would include all the features of the Scout.  However, to develop the software it is useful to split these features up to make it more manageable.

# References