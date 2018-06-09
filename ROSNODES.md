# Summary
All ROS Nodes for the ICARUS System are built on a template node.  This allows a common set of features and provides easier development and debugging.  The Template Node consists of the following:
  * Process [.h/.cpp] 
  * Node [.h/.cpp]
  * Unit Test [.cpp]
  * Sample Launch File [.launch]
  * README [.md]
# Common Features to all Nodes
The following is a brief list of features that are common to all Nodes, with a few exceptions
 * Timing: Every Node (except the TimeMaster Node) reads a PPS ROS Topic and runs at a defined interval, and synchronized to this PPS input.  The TimeMaster Node generates the PPS ROS Topic.
 * Configuration: Every Node requests the /Device service (from the Master Node) to provide its Process whatever Device information it needs to initialize/run. The Master Node generates this information.
 * Firmware: Every Node publishes Firmware Information at 10 Second intervals
 * Heartbeat: Every Node publishes a Heartbeat at 10Hz
 * Logging: Every Node/Process is able to write to a log file at different severity levels.  The minimum severity level to be output to this log file can be configured in the Node Launch file.

# Overview
## Node
The Node software itself is designed to have as little logic as possible.  The Node is primarily involved with:
 * Subscribing to inputs from other Nodes
 * Publishing outputs to different Nodes
 * Running different pieces of code at defined time intervals
 * Generating Firmware information
 * Initializing the Node Process

The Node may also be responsible for the following:
 * Running multiple threads for a given Task
 * Talking to external devices that the Process would have no knowledge to how to communicate with
 * 
## Process
The Node process is much more specific to the task at hand, but is still general in construction to other Process codes.  The Process is responsible for:
 * Receiving inputs from the Node
 * Processing the inputs and generating diagnostic information
 * Setting outputs for the Node to publish
 * Running Self Diagnostics

Some important things to note for the Process:
 * Have no knowledge of the real world time.  This allows the Unit Test to dictate an artificial time source.  i.e., the Process is updated every time step and given the time since it was last updated in seconds (it does not compute this itself).  As such, the Unit Test can call a process with an arbitrary time step (such as .01 seconds or 300000 seconds) without having to actually wait that long.
 * The Process self-initializes based on the Device information that it is provided.  The Node requests all Device information for the Device it is running on, and passes all this to the Process.  The Process then picks what Device information it needs to run a given Task and initializes.  For example, if the Process is to control a Raspberry Pi Hat, the Device information will also contain all GPIO pins and pin types, and the Process will then initialize its logic accordingly.
## Unit Test
For every Node, a Unit Test is built.  The purpose of the Unit Test is to exercise the logic of the Process as much as possible, including corner cases and such, to lessen the time required for debugging when running the system.  The Unit Test framework used throughout is gtest.
## Sample Launch File
A Sample Launch file is provided for every Node.  This gives information on how to run the Node.
## README
Each Node also provides a README file.  This file contains any information on configuration parameters, usage instructions, development history, etc.

# References