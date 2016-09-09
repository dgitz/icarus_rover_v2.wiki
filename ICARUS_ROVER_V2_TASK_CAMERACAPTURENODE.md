# CAMERA CAPTURE NODE
## Package Info
* Required packages: cv_bridge

## Build Info
> add_executable(cameracapture_node src/Vision/cameracapture_node.cpp)
> target_link_libraries(cameracapture_node ${OpenCV_LIBRARIES} ${catkin_LIBRARIES} ${Boost_LIBRARIES} ${TinyXML_LIBRARIES} ${roscpp_LIBRARIES} logger resourcemonitor)


## Sample Launch File
[Launch File]
(https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/cameracapture_node.launch)

## Target
Control Modules

## Development Branch
vision

## Purpose
Provide a raw image and an processed image to ROS Nodes.  The images are defined by launch file parameters and the different parameters used to define how it is processed are taken from subscribing to ROS topics.
## Development History
7-Sep-2016
Updated task with template code.  
8-Sep-2016
Put in edge detector.

## References
http://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/canny_detector/canny_detector.html