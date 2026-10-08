# Braccio

## What is Braccio?

The Braccio is a programmable robotic arm. It can be assembled in various configurations to perform tasks like moving objects, and you can control the Braccio using the Tactigon Shape app. We have already created blocks to make it fun to use. 


### Open/Close Gripper
You can send a command to open or close the gripper using this block. With it, you can pick up an object and drop it wherever you want.

The gripper is the part of the Braccio arm that acts like a hand, allowing it to pick up, hold, or release objects. It typically consists of two "fingers" that open and close to grasp items securely.

https://github.com/user-attachments/assets/59088a8c-cb70-4910-a191-52c1c5d1f0c4

### Rotate Wrist Vertically/Horizontally

The wrist is the joint that connects the gripper to the rest of the Braccio arm, enabling flexible movement like rotation or tilting. It allows the gripper to adjust its orientation for precise positioning of objects.

https://github.com/user-attachments/assets/1d4e067f-a614-4724-b384-399c707c12e9

### Move to a position

The Braccio robot arm uses a 3D coordinate system to move:

- **X-axis (left ↔ right):**  
  - Negative = left, Positive = right  
  - Example: X = -200 → left, X = 200 → right  

- **Y-axis (back ↔ forward):**  
  - Lower = backward, Higher = forward  
  - Example: Y = 50 → backward, Y = 250 → forward  

- **Z-axis (down ↔ up):**  
  - Lower = down, Higher = up  
  - Example: Z = -50 → down, Z = 150 → up  

Using move block, you tell the arm where to go in 3D space. The graph shows which positions the arm can actually reach—if a point is outside the range, the arm can't go there.

Here is a graph that you can easily find the values that you can pass.

<img src="https://github.com/user-attachments/assets/4dee4ef3-42de-4510-86d0-38d42af2bf94" alt="tap and hold" width="800"/>

![Valid Position Analysis for Braccio Arm](https://github.com/user-attachments/assets/f9101f22-7062-4442-9875-a16c978bd26b)


Now, let's move the Braccio device! You can use the Move block within the Braccio category, which takes three values: X, Y, Z.

For example, to move from one position to another, you can try this:

https://github.com/user-attachments/assets/9037a45c-81af-43be-9ddd-1c47ee0deed6


Check it out!

## How to connect Braccio 

We will guide you step by step on how to connect the Braccio device with the Tactigon Shape.

First, make sure that both the Braccio and Tactigon Shape are powered correctly. Once powered on, the Braccio will align to a straight position.

Next, open the Tactigon Shape app and click on the Braccio icon.

![image](https://github.com/user-attachments/assets/b1bd45ff-e4eb-487f-b3a5-e657ccb0887a)

You will see that our app is searching for the Braccio device. Once it is found, you can assign a name and save it.

![image](https://github.com/user-attachments/assets/c063066e-32aa-4b9c-8382-5dce9d3ce13b)

Now, click 'Start Braccio' to connect to the device.

![image](https://github.com/user-attachments/assets/05898653-cfc3-4311-a7c7-db4ca96472fe)

Perfect! Now the Braccio is connected, and you can move it or send any commands to the Braccio device.
