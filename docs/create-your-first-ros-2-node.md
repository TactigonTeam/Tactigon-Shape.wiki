# Create Your First ROS 2 Node


https://github.com/user-attachments/assets/8f61d2fc-137c-4f92-a548-4e83b170c74b

## Overview

This guide explains how to create, configure, run, and integrate a custom ROS 2 Python node with Tactigon SHAPE.
The `example_node` package is provided as a reference implementation.
It demonstrates how to create a ROS 2 node that subscribes to a topic, receives a message, and publishes a response on another topic.
The node runs in a dedicated Docker container and communicates with Tactigon SHAPE through the ROS 2 network.
The example uses a Vulcanexus Docker image based on ROS 2 Jazzy to provide the ROS 2 environment. Vulcanexus is used here as the runtime environment for the node.

## Package Architecture

The following tree shows the location and purpose of the files involved in the `example_node` implementation.

```text
Tactigon-Shapes/
┣━ 📁 ros/
┃  ┣━ 📁 msgs/                  # Custom ROS 2 message definitions
┃  ┗━ 📁 nodes/                 # ROS 2 Nodes source code
┃     ┗━ 📁 example_node/
┃        ┣━ 📁 example_node/    # Python package source code
┃        ┃  ┣━ 📄 __init__.py   # Python package initialization
┃        ┃  ┣━ 📄 main.py       # Application entry point
┃        ┃  ┣━ 📄 models.py     # Configuration data model
┃        ┃  ┗━ 📄 node.py       # ROS 2 Node implementation
┃        ┣━ 📁 resource/
┃        ┃  ┗━ 📄 example_node  # Empty marker file for colcon
┃        ┣━ 📄 config.json      # Node configuration parameters
┃        ┣━ 📄 CMakeLists.txt   # CMake build configuration (unused)
┃        ┣━ 📄 Dockerfile       # Docker image build instructions
┃        ┣━ 📄 entrypoint.sh    # Container startup script
┃        ┣━ 📄 package.xml      # Package metadata and dependencies
┃        ┣━ 📄 setup.cfg        # Python executable installation settings
┃        ┗━ 📄 setup.py         # Python package installation configuration
┗━ ... (other Tactigon SHAPE files)
```

The package is organized into three main parts:

- **Python source code:** contains the application entry point, configuration model, and ROS 2 node implementation.
- **Package configuration:** defines the package metadata, dependencies, executable entry point, and runtime parameters.
- **Docker configuration:** defines how the node is built and started inside its own container.

The `CMakeLists.txt` file is present in the package, but it is not used by the current implementation.
The package is configured as an `ament_python` package through `package.xml`.

## Network Architecture

The custom ROS 2 node runs in a dedicated Docker container and communicates with the Tactigon SHAPE container over the shared ROS 2 network.

![](images/create_your_first_ros_2_node_architecture.png)

This decoupled container architecture provides three key benefits:
- Dependency Isolation: Custom Python libraries, drivers, or ROS 2 dependencies remain confined inside `example_node_container` without risking conflicts with the core `tactigon-shapes` environment.
- Bidirectional DDS Discovery: Connecting both containers to the `Tactigon-net` bridge allows ROS 2 nodes to automatically discover each other and exchange messages in real time over standard DDS topics.
- Independent Lifecycle: You can build, start, stop, or debug your custom node container independently without restarting or rebuilding the main Tactigon SHAPE application.

## Prerequisites

Before starting, make sure you have:

- A working Tactigon SHAPE environment.
- Docker installed and running.
- Access to the Tactigon SHAPE project files.
- Basic familiarity with ROS 2 concepts, such as nodes, topics, publishers, and subscribers.
- Basic knowledge of Python.

The example is designed to run as a separate Docker container alongside Tactigon SHAPE.

## Installation

The `example_node` package is built inside a Docker image. Its build instructions are defined in the `Dockerfile`.

### Dockerfile

```dockerfile
FROM eprosima/vulcanexus:jazzy-base

WORKDIR /app
COPY ./nodes/example_node /app/example_node
RUN chmod +x /app/example_node/entrypoint.sh

SHELL ["/bin/bash", "-c"]
RUN source /opt/vulcanexus/jazzy/setup.bash && \
    colcon build --packages-select example_node

ENTRYPOINT ["/app/example_node/entrypoint.sh"]
```

The Dockerfile performs the following operations:

1. Uses the `eprosima/vulcanexus:jazzy-base` image as the starting environment.
2. Sets `/app` as the working directory.
3. Copies the `example_node` package into the container.
4. Makes `entrypoint.sh` executable.
5. Sources the Vulcanexus ROS 2 environment.
6. Builds the `example_node` package using `colcon`.
7. Configures `entrypoint.sh` as the container entry point.

The package is built with:

```bash
colcon build --packages-select example_node
```

Since the package uses `ament_python`, `colcon` builds and installs it using the Python package configuration.

### ROS 2 Package Configuration

The ROS 2 package metadata is defined in `package.xml`.

```xml
<package format="3">
    <name>example_node</name>
    <version>0.0.1</version>
    <depend>rclpy</depend>
    <depend>example_interfaces</depend>
    <depend>std_msgs</depend>
    <export>
        <build_type>ament_python</build_type>
    </export>
</package>
```

This file:

- Defines the package name and version.
- Declares the ROS 2 dependencies.
- Specifies `ament_python` as the package build type.

The package uses:

- `rclpy` to implement ROS 2 functionality in Python.
- `std_msgs` for standard message types, such as `String`.
- `example_interfaces` as a declared package dependency.

### Python Package Installation

The `setup.py` file defines how the Python package is installed and which executable is exposed to ROS 2.

The relevant entry point is:

```python
entry_points={
    'console_scripts': [
        'example_node = example_node.main:main',
    ],
},
```

This registers the `example_node` executable and associates it with the `main()` function in `example_node/main.py`.
The package also contains an empty marker file:

```text
resource/example_node
```

This file is used by the ROS 2 package installation system.
The `setup.cfg` file specifies where the executable scripts are installed:

```ini
[develop]
script_dir=$base/lib/example_node

[install]
install_scripts=$base/lib/example_node
```

This allows the ROS 2 command `ros2 run` to locate the executable.

**Note:** A `CMakeLists.txt` file is also present in the package, but it is not used by this implementation. The build type declared in `package.xml` is `ament_python`.

## Running

When the Docker container starts, it executes the `entrypoint.sh` script.

### Entrypoint Script

```bash
#!/bin/bash
set -e

source /opt/vulcanexus/jazzy/setup.bash
source ./install/setup.bash

exec ros2 run example_node example_node /app/example_node/config.json
```

The script performs the following operations:

1. Loads the global ROS 2 environment.
2. Loads the local workspace environment generated during the package build.
3. Starts the `example_node` executable.
4. Passes the path to `config.json` as a command-line argument.

The node is launched with:

```bash
ros2 run example_node example_node /app/example_node/config.json
```

The configuration file path is passed to the Python application, which uses it to initialize the node.

### Docker Compose Configuration

To communicate with Tactigon SHAPE, the custom ROS 2 node must be connected to the same Docker network as the `tactigon-shapes` service.
The following is an example of the Docker Compose configuration for the custom node:

```yaml
example-node:
  build:
    context: ./ros
    dockerfile: nodes/example_node/Dockerfile
  container_name: example_node_container
  restart: unless-stopped
  networks:
    - tactigon-net
```

Make sure that both the `tactigon-shapes` service and the custom node are connected to the `tactigon-net` network.
The `tactigon-shapes` service does not explicitly configure a `ROS_DOMAIN_ID`. Therefore, the custom node does not need to define this variable either: ROS 2 uses domain ID `0` by default when no other value is configured.

If a different domain ID is explicitly configured for the custom node, it may not be able to discover and communicate with the nodes running in the `tactigon-shapes` container.

**Important:** Sharing the Docker network provides network connectivity between the containers.
ROS 2 discovery also requires compatible domain configuration and suitable network settings.

```yaml
    environment:
      - ROS_DOMAIN_ID=0
```

## Step by Step

This section describes how the Python files work together and how to exchange messages between the custom node and Tactigon SHAPE.

### 1. Configure the Node

The node parameters are stored in `config.json`.

```json
{
    "debug": true,
    "subscription_topic": "example_subscription",
    "publish_topic": "example_publish"
}
```

The configuration contains three parameters:

| Parameter | Description |
|---|---|
| `debug` | Enables or disables the debug flag. |
| `subscription_topic` | Name of the topic the node subscribes to. |
| `publish_topic` | Name of the topic the node publishes to. |

Using an external JSON file makes it possible to change the topic names and debug flag without modifying the Python source code.

### 2. Define the Configuration Model

The `models.py` file defines the `ExampleConfig` data model.

```python
@dataclass
class ExampleConfig:
    debug: bool = False
    subscription_topic: str = "example_subscription"
    publish_topic: str = "example_publish"

    @classmethod
    def FromJSON(cls, json: dict):
        return cls(
            json.get("debug", False),
            json.get("subscription_topic", "example_subscription"),
            json.get("publish_topic", "example_publish"),
        )
```

The `ExampleConfig` dataclass represents the node configuration using typed Python attributes.

The `FromJSON()` class method converts the dictionary loaded from the JSON file into an `ExampleConfig` instance.

If a parameter is missing from the JSON file, the method uses its default value.

### 3. Initialize the ROS 2 Node

The `main.py` file is the application entry point.

Its main responsibilities are:

- Reading the configuration file path from the command-line arguments.
- Initializing the ROS 2 context.
- Creating the `ExampleNode` instance.
- Keeping the node running.
- Destroying the node and shutting down ROS 2 when execution ends.

The main functions are:

```python
def main(args=None):
    config_path = sys.argv[1] if len(sys.argv) > 1 else None
    if not config_path:
        get_logger(ExampleNode.__name__).error("Cannot start Example node. Config file path is missing")
        return
    spin_node(config_path, args)

def spin_node(config_path: str, args=None):
    rclpy.init(args=args)
    node = ExampleNode(config_path)
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    node.destroy_node()
    rclpy.try_shutdown()
```

The configuration file path is read from `sys.argv[1]`, which corresponds to the argument passed by `entrypoint.sh`.

The `spin_node()` function initializes ROS 2 and creates the node. The call to `rclpy.spin()` keeps the node active so that it can process incoming messages.

When the process is interrupted, the node is destroyed and the ROS 2 context is shut down.

### 4. Implement the Node Logic

The `node.py` file contains the actual ROS 2 node implementation.

The `ExampleNode` class inherits from `rclpy.node.Node` and creates a subscriber and a publisher.

```python
class ExampleNode(Node):
    def __init__(self, config_path: str):
        Node.__init__(self, ExampleNode.__name__)
        self.config = self.load_config(config_path)

        self._subscriber = self.create_subscription(
            String,
            self.config.subscription_topic,
            self.on_message,
            10
        )

        self._publisher = self.create_publisher(
            String,
            self.config.publish_topic,
            10
        )

    def on_message(self, msg: String):
        self.get_logger().info(f"Received message: {msg.data}")
        self._publisher.publish(String(data=f"Echo: {msg.data}"))
```

The node uses the configuration to determine which topics to subscribe to and publish on.

Its behavior is:

1. Creates a subscriber on `example_subscription`.
2. Waits for incoming `String` messages.
3. Calls `on_message()` when a message is received.
4. Logs the received message.
5. Publishes a new `String` message on `example_publish`, containing the prefix `Echo: ` followed by the received text.

For example, if the node receives:

```text
Hello World!
```

it publishes:

```text
Echo: Hello World!
```

### 5. Connect the Node to Tactigon SHAPE

Once the custom node is running, it can exchange ROS 2 messages with Tactigon SHAPE.

There are two important points to consider when configuring this integration.

#### External Nodes and ROS 2 Configurations

The **ROS 2 configurations** panel in the Tactigon SHAPE web interface is intended to run ROS 2 packages inside the `tactigon-shapes` container.

When a node is launched through this panel, the command follows this structure:

```bash
ros2 run <package> <node> --ros-args --params-file /app/config/ros2/parameters/<file>.yaml
```

The `example_node` package should **not** be added through this panel.

This is because:

- `example_node` runs in its own Docker container.
- It is not built inside the `tactigon-shapes` container.
- It expects a JSON configuration file path through `sys.argv[1]`, rather than a YAML parameter file passed through `--ros-args --params-file`.

Use the ROS 2 configurations panel for packages that are already installed inside the `tactigon-shapes` container and support the expected ROS 2 parameter configuration.

#### Configure the Tactigon SHAPE Blocks

To test the communication between Tactigon SHAPE and `example_node`, configure the blocks as follows.

**A. Receive the node response**

Add an `On topic` block with these settings:

| Setting | Value |
|---|---|
| Topic | `example_publish` |
| Type | `String` |
| Variable | `payload` |

The `example_publish` topic is where the Python node publishes its response.

Place the `Debug payload` block inside the `do` branch of the `On topic` block.

This ensures that the debug block is executed when a message is received. If it is placed directly in the main loop, it may print `None` before any response arrives.

**B. Send a message to the node**

In the main `Loop` block, add a `Publish message` block with these settings:

| Setting | Value |
|---|---|
| Topic | `example_subscription` |
| Message type | `String` |
| Message | `String(data="Hello World!")` |

The `example_subscription` topic is where the Python node listens for incoming messages.

After the publish block, add a `Sleep for 3 seconds` block to avoid sending messages continuously and flooding the ROS 2 network.

The expected communication flow is:

![](images/create_your_first_ros_2_node_shape.png)

## Conclusion

The `example_node` package provides a basic example of how to extend Tactigon SHAPE with a custom ROS 2 Python node.
The implementation separates the node logic, configuration, ROS 2 package metadata, and Docker setup into different files.
The node runs in its own container and communicates with Tactigon SHAPE through ROS 2 topics.
When integrating an external node, make sure it is connected to the same `tactigon-net` Docker network as Tactigon SHAPE.
Also verify that the ROS 2 domain configuration is compatible and that the topic names and message types are correctly configured.

## Next Step

Use `example_node` as a starting point to develop custom ROS 2 nodes for your application.
You can extend the example by changing its topic configuration, adding new subscribers or publishers, or implementing additional processing logic.

## Reference

- [Tactigon SHAPE – ROS 2 (Robot Operating System)](https://github.com/TactigonTeam/Tactigon-Shape/wiki/ros-2-robot-operating-system)
- [ROS 2 Documentation](https://docs.ros.org/)
- [Vulcanexus Documentation](https://docs.vulcanexus.org/)
