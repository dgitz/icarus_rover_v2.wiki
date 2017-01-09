# CAMERA CAPTURE NODE
## Package Info
* Required packages: cv_bridge

## Build Info
> add_executable(cameracapture_node src/Vision/cameracapture_node.cpp)
> target_link_libraries(cameracapture_node ${OpenCV_LIBRARIES} ${catkin_LIBRARIES} ${Boost_LIBRARIES} ${TinyXML_LIBRARIES} ${roscpp_LIBRARIES} logger resourcemonitor)


## Sample Launch File
[Launch File]
(https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/src/Vision/sample_node.launch/cameracapture_node.launch)

## Target
Control Modules

## Development Branch
vision

## Purpose
This node has multilpe modes of operation:
### capture
Uses openCV to capture a video stream from a specified video device.

### resample
Reads a image topic and converts to a specified image size.  The following image encodings are currently supported:
- rgb8 : Standard image encoding for color cameras.
- 32FC1 : image encoding for a depth image.

Multiple images of different types and desired resolutions can be read.  In the launch file, each image that needs to be resampled requires the following config parameters:
- image_topic<x>
- image_encoding<x>
- image_width<x>
- image_height<x>

Where <x> is an id that starts at 1 and increments for each new image.
## Development History
1-Dec-2016 DPG 
Add documentation for resampling.
7-Sep-2016
Updated task with template code.  
8-Sep-2016
Put in edge detector.

## References
http://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/canny_detector/canny_detector.html