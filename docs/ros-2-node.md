# ROS 2 Node

![video]()

## Overview

A **ROS 2 Node** is an independent software component that performs a specific function within a robotic system.
A ROS 2 application is generally composed of multiple nodes, each responsible for a specific task. Together, these nodes form a complete robotic system.
Nodes can be compared to LEGO bricks: each brick has its own purpose, but multiple bricks can be connected to build a more complex structure.
For example, one node might control the robot's wheels, another might read sensor data, while another handles camera information.

### Node Communication

Nodes communicate with each other by exchanging messages through **Topics**.
A Topic is a communication channel that allows nodes to exchange information without needing to be directly connected to each other.
There are two main communication mechanisms:

- **Publisher:** sends messages to a Topic.
- **Subscriber:** receives messages published on a Topic.

A node can publish information, subscribe to information, or perform both operations.
Each Topic is associated with a specific **Message Type**, which defines the structure and format of the information being exchanged.
This communication mechanism allows independent nodes to share information and coordinate their operations within the same ROS 2 network.

## ROS 2 Blocks in Tactigon Shape

Tactigon Shape provides several blocks to interact with ROS 2 Nodes and Topics.
The available blocks are organized into three categories:

### Topic Blocks

Topic blocks manage communication channels:

- **On topic:** listens for messages published on a specific Topic.
- **Publish:** sends messages to a specific Topic.
- **List:** retrieves the currently active Topics and their associated message types.

### Message Types

In Tactigon SHAPE, the **Type** field defines the format of the messages exchanged through ROS 2 Topics.

The available message types include:

- **Standard types:**
  - `String`: textual data.
  - `Int64`: integer values.
  - `Bool`: Boolean values (`true` or `false`).
  - `Float64`: floating-point values.

- **Custom types:**
  - `Log`
  - `Point2D`
  - `Marker`
  - `MarkerList`

Custom message types allow SHAPE to exchange more structured data than simple primitive values. Their fields and structure depend on the corresponding message definitions.

## Conclusion

ROS 2 Nodes are the fundamental building blocks of a ROS 2 application. Each node performs a specific function and can communicate with other nodes through Topics.
Publishers and Subscribers provide the mechanisms for exchanging messages, while Message Types define the structure of the exchanged information.
Together, these components allow independent software modules to communicate and operate as part of a larger robotic system.

## Next Step

The next section explains how to create your first ROS 2 Node.
