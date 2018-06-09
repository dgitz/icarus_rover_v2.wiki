# Summary
All ROS Nodes for the ICARUS System are built on a template node.  This allows a common set of features and provides easier development and debugging.  The Template Node consists of the following:
  * Process [.h/.cpp] 
  * Node [.h/.cpp]
  * Unit Test [.cpp]
  * Sample Launch File [.launch]
  * README [.md]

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
## Unit Test
For every Node, a Unit Test is built.  The purpose of the Unit Test is to exercise the logic of the Process as much as possible, including corner cases and such, to lessen the time required for debugging when running the system.  The Unit Test framework used throughout is gtest.
## Sample Launch File
A Sample Launch file is provided for every Node.  This gives information on how to run the Node.
## README
Each Node also provides a README file.  This file contains any information on configuration parameters, usage instructions, development history, etc.

# References