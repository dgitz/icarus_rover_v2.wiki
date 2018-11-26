# Summary
[Troubleshooting Guide](https://www.dropbox.com/s/adm3yitzqyvatmw/Troubleshooting.docx?dl=0)

# Device Driver Testing Programs

# Program Profiling
In each ROS Node Launch file that should be profiles, insert the tags:

> launch-prefix="valgrind --tool=callgrind --callgrind-out-file='callgrind.listener.%p' " 

in the "<node" element and run the Node.  The output of this profiling should go to ~/.ros/callgrind.listiner.<PID>

Then run:
> kcachegrind ~/.ros/callgrind.listiner.<PID>

# Core Dumps

# References