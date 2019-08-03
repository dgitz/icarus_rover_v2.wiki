# Summary
[Troubleshooting Guide](https://www.dropbox.com/s/adm3yitzqyvatmw/Troubleshooting.docx?dl=0)

# Live Debugging
Some nodes support more detailed logging when given the proper command.  For example, the following will tell all supported Nodes that publish Sensor topics to change their debug level to 1:
`rostopic pub --once /command eros/command '{Command: 14,Option1: 4, Option2: 1}'`

# System Resource Monitoring
## Dashboard
In a browser window, enter the URL: http://<DEVICE>:81

# Device Driver Testing Programs

# Program Profiling
## CPU and RAM Usage
1. Launch the System
2. Open a new terminal and type:
> cd ~/bags/
> mkdir <DATE> && cd <DATE>
> rosbag record -a
## Function Calls
In each ROS Node Launch file that should be profiles, insert the tags:

> launch-prefix="valgrind --tool=callgrind --callgrind-out-file='callgrind.listener.%p' " 

in the "<node" element and run the Node.  The output of this profiling should go to ~/.ros/callgrind.listiner.<PID>

Then run:
> kcachegrind ~/.ros/callgrind.listiner.<PID>

# Core Dumps
1. In the Node that is crashing add to the launch file launch tag:
> launch-prefix="gdb -ex run --args"
3. To find where the program coredumps, type "bt"
4. To add a breakpoint, type "break <Class>::<Function> :<LINENUMBER>

# References