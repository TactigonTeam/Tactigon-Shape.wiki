# CAMERA TRACKING NODE EXAMPLE


https://github.com/user-attachments/assets/665ee32b-9010-4c96-91ab-404e463f3f30


## Overview

This guide demonstrates how to combine ROS 2 camera tracking and Tactigon Skin touch input to control an Arduino Braccio robotic arm using Tactigon SHAPE.
The example combines two different interaction methods:

- **Vision-based interaction:** a ROS 2 camera-tracking node detects the ArUco marker selected through a pointing interaction. SHAPE receives the marker ID and uses it to control the horizontal position of the robotic arm.
- **Touch-based interaction:** Tactigon Skin sends touch gestures to SHAPE over Bluetooth Low Energy (BLE). A single tap controls the gripper, while a two-finger tap changes the vertical position of the arm.

By combining these input sources, the project demonstrates how SHAPE can integrate different technologies into a single robotic control application.

## Prerequisites

Before starting, make sure you have:

- Tactigon SHAPE installed and running.
- A ROS 2 environment connected to SHAPE.
- A camera-tracking node publishing the selected marker on the `camera_tracking/pointing` topic.
- The ROS 2 message type `Marker` available in your environment.
- A BLE adapter available on the computer running SHAPE.
- Tactigon Skin configured and available over BLE.
- An Arduino Braccio connected and ready to receive movement commands.

## Installation

This example requires the ROS 2 camera-tracking node, Tactigon Skin, and the Arduino Braccio to be available before configuring the SHAPE application.

Make sure that:

1. The camera-tracking node is running in the ROS 2 environment and publishing marker information.
2. The `Marker` message type is available to SHAPE.
3. Tactigon Skin can connect to the computer through Bluetooth Low Energy.
4. The Arduino Braccio is connected and ready to receive movement commands.

The camera-tracking node must publish the selected marker ID on:

```text
camera_tracking/pointing
```

The topic uses the `Marker` message type.

## Running

Once the required components are available and the SHAPE application is configured, you can start the robot control application.

1. Start the ROS 2 camera-tracking node.
2. Verify that it publishes messages on `camera_tracking/pointing`.
3. Open the Shape in Tactigon SHAPE.
4. Check that Tactigon Skin is connected over BLE.
5. Make sure the Arduino Braccio is ready.
6. Click the toggle button in the top-left corner of the SHAPE interface to start the Shape.

After starting the application, you can test the different interactions:

- Use the pointing interaction to select ArUco Marker `0` or `1` and check that the arm moves along the X axis.
- Perform a `SINGLE TAP` on Tactigon Skin to open or close the gripper.
- Perform a `TWO FINGER TAP` to switch the arm between the configured vertical positions.

When you finish testing, click the toggle button in the top-left corner again to stop the Shape.

## Step by Step

This section explains how the SHAPE blocks are configured and how each interaction controls the robotic arm.

### 1. Configure the ROS 2 Subscription and Initial Position

The project uses a ROS 2 subscription to receive the marker selected through the camera-tracking interaction.

Add an **On topic** block configured with the following parameters:

| Setting | Value |
|---|---|
| Topic | `camera_tracking/pointing` |
| Message type | `Marker` |

The block receives incoming messages and makes their content available through the `payload` variable.
Extract the marker ID from `payload` and store it in the `marker_id` variable.

In the **Setup** block, initialize the variables and move the Braccio to its starting position:

| Variable / Command | Initial value |
|---|---|
| `position_state` | `true` |
| `gripper_state` | `false` |
| `x` | `0` |
| Initial robot position | `Move (x: 0, y: 200, z: 50)` |

The `position_state` variable tracks the vertical position of the arm, while `gripper_state` tracks whether the gripper is open or closed.
The `x` variable stores the current horizontal position.

![](images/camera_tracking_node_example_on-topic-block&setup-block.png)

### 2. Control the Horizontal Position with ROS 2 Marker Tracking

Inside the main **Loop** block, the Shape checks the marker ID when `position_state` is `true`.

The two marker IDs are mapped to horizontal movements:

| Marker ID | Change to `x` | Action |
|---|---:|---|
| `0` | `-10` | Move the arm in the negative X direction |
| `1` | `+10` | Move the arm in the positive X direction |

After updating `x`, the Shape sends the movement command:

```text
Move (x: x, y: 200, z: 50)
```

The `marker_id` variable is then reset to `999`, so the same marker selection is not processed again as a new event.
Marker-based horizontal movement is enabled only when `position_state` is `true`, meaning that the arm is in its upper position.

This prevents unintended horizontal movements while the arm is lowered.

[3.9.1.2 CAMERA TRACKING NODE EXAMPLE_loop-block.webm](https://github.com/user-attachments/assets/ea114e24-bf5b-4439-830c-f1da6a6ed3dc)

### 3. Control the Gripper with Tactigon Skin

Tactigon Skin sends touch events to SHAPE over Bluetooth Low Energy.
The Shape checks for the `SINGLE TAP` event to control the robotic arm's gripper.
The `gripper_state` variable determines which command is sent:

- If `gripper_state` is `true`, the Shape sends `Gripper Close` and sets `gripper_state` to `false`.
- Otherwise, it sends `Gripper Open` and sets `gripper_state` to `true`.

Each single tap therefore switches the gripper between its open and closed states.

### 4. Change the Vertical Position with Tactigon Skin

The `TWO FINGER TAP` event toggles the arm between two predefined vertical positions.
The `position_state` variable determines the target position:

- If `position_state` is `true`, the Shape sends:

  ```text
  Move (x: x, y: 200, z: 3)
  ```

  It then sets `position_state` to `false`.

- Otherwise, the Shape sends:

  ```text
  Move (x: x, y: 200, z: 50)
  ```

  It then sets `position_state` to `true`.

This allows the user to switch the arm between its lowered and upper positions using a two-finger tap.
The same `position_state` variable also controls whether marker-based horizontal movement is enabled.

### 5. Complete Control Logic

The application combines the three interactions into a single Shape:

| Input | Technology | Action |
|---|---|---|
| ArUco Marker `0` | ROS 2 camera tracking | Move the arm along the negative X direction |
| ArUco Marker `1` | ROS 2 camera tracking | Move the arm along the positive X direction |
| `SINGLE TAP` | Tactigon Skin over BLE | Toggle the gripper between open and closed |
| `TWO FINGER TAP` | Tactigon Skin over BLE | Toggle the arm between the two Z positions |

The video below shows the complete Shape logic, including marker-based movement, gripper control, and vertical positioning.

[Watch the ROS 2 and BLE robot control demo](video dimostrazione)

## Conclusion

This project demonstrates how Tactigon SHAPE can combine computer vision and wearable interaction to create a more natural and flexible approach to robotic control.
By combining ROS 2 and Bluetooth Low Energy, different input sources can be integrated into a single application.
Users can interact with a robotic arm through both pointing gestures and touch interactions.
This example highlights the flexibility of SHAPE as a visual programming environment for robotics, allowing different technologies and devices
to work together within the same application.

The same approach can be extended to more advanced robotic applications by integrating additional sensors, input devices, and actuators.

## Next Step

Use this example as a starting point for developing your own multimodal robotic control applications with Tactigon SHAPE.
You can adapt the marker mapping, movement increments, and robot coordinates to suit a different robot or workspace.

Before running an adapted application, check:

- The marker IDs and their mapping to movements.
- The horizontal movement increment.
- The Y and Z coordinates.
- The movement limits of the robot.

Always verify the robot's movement limits before testing new configurations.

## Reference

For more information about the ROS 2 features used in this project, see the following guides:

- [Getting started with ROS 2 in Tactigon SHAPE](futuro link dell'introduzione di ROS 2) — learn how to configure ROS 2 communication in SHAPE.
- [ROS 2 blocks in Tactigon SHAPE](futuro link dei nodi di ROS 2) — learn how to use the `On topic` block and handle incoming message data through `payload`.
