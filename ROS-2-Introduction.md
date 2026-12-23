# ROS 2 (Robot Operating System)


https://github.com/user-attachments/assets/e4142dc1-8c95-41ac-99ef-a914b2cc63a1


## Overview

ROS 2 (Robot Operating System 2) is a framework designed to help developers build and manage robotic applications.
Despite its name, ROS 2 is not a traditional operating system like Windows or Linux.
Instead, it provides a software infrastructure that allows the different hardware and software components of a robot to communicate with each other.
It provides pre-built libraries and tools that simplify the development of robotic applications, reducing the need to implement communication functionalities from scratch.

To simplify the setup and management of ROS 2, Tactigon Shape uses **Vulcanexus**, an all-in-one distribution developed by eProsima.

Vulcanexus includes Fast DDS, a communication middleware, and essential development tools required to work with ROS 2.

## Prerequisites

To access the ROS 2 environment provided by Tactigon Shape, the following components are required:

- Docker.
- Tactigon Shape installed and running.

## Installation

Tactigon Shape provides a preconfigured ROS 2 environment through Docker. Therefore, no additional ROS 2 installation is required when using this environment.
Alternatively, ROS 2 can be installed locally using Vulcanexus Jazzy, a distribution based on ROS 2.
For local installation, refer to the official [Vulcanexus Installation Guide](https://docs.vulcanexus.org/).

## Running

To access the ROS 2 environment provided by Tactigon Shape, open a terminal and execute:

```bash
docker exec -it tactigon-shapes bash
```

This command opens a shell inside the `tactigon-shapes` container, providing access to the ROS 2 environment.

## Conclusion

ROS 2 provides the software infrastructure required to connect and coordinate the hardware and software components of robotic systems.
Through its libraries, tools and communication mechanisms, it simplifies the development and integration of robotic applications.
Vulcanexus further simplifies the use of ROS 2 by providing an integrated distribution with the necessary communication middleware and development tools.

## Next Step

The next section introduces ROS 2 Nodes, one of the fundamental components of the ROS 2 architecture.

## Reference

- [eProsima – Vulcanexus Documentation](https://docs.vulcanexus.org/)