# CAMERA CAPTURE NODE
## Package Info
* Required packages: cv_bridge

## Build Info
* Add cv_bridge to: find_package(catkin REQUIRED COMPONENTS)...
* Add ${OpenCV_INCLUDE_DIRS} to: include_directories(...)

```
find_package(OpenCV)

add_library(logger util/logger.cpp)
add_library(resourcemonitor util/resourcemonitor.cpp)
add_library(visionhelper util/visionhelper.cpp)

add_executable(cameracapture_node src/Vision/cameracapture_node.cpp)
target_link_libraries(cameracapture_node ${OpenCV_LIBRARIES} ${catkin_LIBRARIES} ${Boost_LIBRARIES} ${TinyXML_LIBRARIES} ${roscpp_LIBRARIES} logger resourcemonitor visionhelper)
```


## Sample Launch File
[Launch File]
(https://github.com/dgitz/icarus_rover_v2/blob/ros_dev/src/Vision/sample_node.launch/cameracapture_node.launch)

### Common Launch Parameters
 *  'loop_rate': Cycle rate of Medium Rate Code, in Hz.  Fast and VeryFast Rate Codes are multiplied by 10 and 100 respectively, while Slow and VerySlow Rate Codes are divided by 10 and 100 respectively. Default is 50.  
 * 'verbosity_level': Mininum logger level to report.  Possible Options are:
  'DEBUG,INFO,NOTICE,WARN,ERROR,FATAL'.  Default Value is: DEBUG
 * 'require_pps_to_start': Not currently supported.

### Unique Launch Parameters
 * 'operation_mode': Operation Mode of Node.  Possible Values are: 
    'capture': Opens video device specified in 'video_device', captures image frame continuously and publishes to topic: <NodeName>/raw_image with type: Sensor_Msgs::Image.
 * 'video_device': Linux video device, expressed as an integer.  This device maps to /dev/video<x>, where <x> is the number specified in the parameter.
 * 'storage_location': The folder location where images should be saved to.  If this parameter is not defined, the node will not store images.

## Target
ComputeModule or ControlModules.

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
8-Jan-2017 DPG
Added image storage mode.  Updated documentation.

1-Dec-2016 DPG 
Add documentation for resampling.

7-Sep-2016
Updated task with template code.  

8-Sep-2016
Put in edge detector.

## References
http://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/canny_detector/canny_detector.html