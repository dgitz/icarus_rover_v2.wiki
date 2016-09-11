# TRACKING NODE
## Package Info
* Required packages: cv_bridge

## Build Info
> add_executable(tracking_node src/Vision/tracking_node.cpp)
> target_link_libraries(tracking_node ${OpenCV_LIBRARIES} ${catkin_LIBRARIES} ${Boost_LIBRARIES} ${TinyXML_LIBRARIES} ${roscpp_LIBRARIES} logger resourcemonitor)


## Sample Launch File
[Launch File]
(https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/software/Launch/tracking_node.launch)

## Target
Compute Modules (Due to Feature Tracking OpenCV code not being able to compile on Raspberry Pi)

## Image Targets
![outlet1](https://dl.dropboxusercontent.com/u/23040168/ICARUS_Rover_v2/Software/targets/outlet/outlet1.jpg)

## Development Branch
vision

## Purpose
Tracks an object in the subscribed image topic based on a command.
## Development History
10-Sep-2016 Created Task.  Started working on target tracking.

## References
http://docs.opencv.org/2.4/doc/tutorials/features2d/feature_flann_matcher/feature_flann_matcher.html