This section provides a comprehensive explanation of each block’s function and purpose, detailing not only what they do but also how they operate within the tactigon shape. We will explore their underlying mechanics, interactions, and overall role in the tactigon shape.

## Import and Export Shapes

it's possible to save Shapes on your computer and share them with other users. follow these quick steps:

### Export
![image](https://github.com/user-attachments/assets/24bc1689-eae1-4432-a29c-dc5d9d11bcb3)

- Select Export (next to Shape name).
- Confirm → File saves as [ShapeName].zip in the Downloads folder

### Import
![image](https://github.com/user-attachments/assets/58a3ced9-3e2a-427d-9eef-c14b1724610b)

- Click Import (top of Shapes list).
- Select .zip → Edit → Save to generate executable.

## Notes
- Choosing a folder or file to import that is not a Shape will cause an error message to show.
- Retro compatibility with the app versions is not possible, importing a Shape from an updated version into an older one could create visual and/or functionality bugs.


# SHAPE VALIDATION
While building your Shape the system checks for errors that could create issues within the created program. these are the errors you may see during editing. The validation occurs when pressing the “save Shape” button, error messages will appear on the top right corner, preventing the saving of the shape.

## Floating Blocks
Any block that is not a function block or a variable setting block (e.g. any block with a left connection, Debug, keyboard Press…) must be connected to another block inside the Main app or a function block. The blocks that CAN stay on top (the most external ones) are:
- The main Tactigon APP
- all function blocks
- "set variable" blocks, connected to the relative value (these blocks will specify the set value only once, before the main program starts)

## Reserved Names
a list of words is forbidden to use as variable or function name in order to avoid conflicts

- the forbidden words are: "zion","code","logging_queue","debug","data","main","tskin","tspeech","gesture","ironBoy","touch","braccio"

![image](https://github.com/user-attachments/assets/c0646a5b-d5a2-421a-bc98-f53c0224e117)

# VARIABLES

Okay, Let's start with the basics. imagine you have a box where you can store different things, like a name, a number, or even your favorite color. 

A **variable** is like that box in the programming world.

Let’s look at an example. If you have a variable called age, you can store the number 20 in it. Later, when your age changes, you can update it to 21. Here, what we’re doing is telling the computer, "Please remember my age so I can use it whenever I need it."

### How to create a variable
Creating a variable is like giving a name to your storage box and putting something inside it. Here is an example of how to create a variable with Tactigon Shape.

https://github.com/user-attachments/assets/9001e75f-9a2e-4f62-a28b-594b858b1e24

### How we can assign something to a variable
After you create the variable, you can easily assign a value by dragging one of our blocks with a value (like a number, word, or color).

Now let the computer remember it for later use.

Example:
Let’s say you want to store a number in a variable, You can follow this video and try on your own.

https://github.com/user-attachments/assets/a2cec112-d2ec-45ca-9187-600994d7e159

If you do not assign a value to a variable, it will give you an error because the variable has not been assigned a value

### How to change the value of my variable
Perfect! Now, I have a variable with a value assigned to it—in this case, 2. Hmm… now I want to increment that value by 1, so I can tell the computer, 'Hey, please add 1 to this variable.'

You can follow this tutorial and try it with your shape.

https://github.com/user-attachments/assets/0826f00d-16c9-470a-9c83-d1cb3b5868ab

# LIST

Okay, but let's say we want to store not just one number or one color. Instead, we want to create multiple values, like grocery items. We could create multiple variables, but that would be time-consuming, and it would be difficult to remember all the variables. That's where a list comes to the rescue.

Think of a list as a container or box that holds multiple things, such as numbers, words, or even other lists.

Example of a List:
Let’s say you have a list of your favorite fruits:
We can create a variable called grocery and make it a list of grocery items. How does that sound?"

### How to create an empty list:
From the following tutorial, you can create an empty list. Along with the tutorial, you can try this on your own as well.

https://github.com/user-attachments/assets/20a139cb-26e4-416e-9816-49006ac35464

### Create list with:
Okay, now it's time to create a list, add some numbers, and at the same time, we can assign that list to a variable. Check this out!

https://github.com/user-attachments/assets/080012fd-9919-4558-9081-6abddfa25419

### Create list with item (block) repeated (number) times:
Imagine you want to say "Hello!" 5 times. Instead of writing it 5 times, you can use a repeat block and set it to 5. 

The computer will then automatically print "Hello!" five times.

In this case, we will show you how to create a list using a variable (here we assigned number 3) and repeat it 7 times. 

https://github.com/user-attachments/assets/5b2ee570-f0d4-4d7c-a36d-a9e129d15f06


### Length of:
The length of a block is the number of items (or elements) inside the list.

Imagine you have a list (array) of grocery items:

`grocery = ["apple", "banana", "carrot"]`

The list has 3 items in it: "apple", "banana", and "carrot". Now the length of this list is 3 because there are 3 items in it. 

https://github.com/user-attachments/assets/b7046602-b1d2-4164-aeeb-ff3950f281e4

### Is empty:
"is empty" block is a way to check if your list has no items inside it.

**Example:**
Let's say you have an empty list:

`grocery = []`

This list has no items in it. If you check whether it's empty, the answer will be "True" because there’s nothing inside the list. In this case "True" means "Yes, it is empty". 

https://github.com/user-attachments/assets/53f10e8e-a992-48bd-8b75-cdb69de0a71b

### In list [list name] find [operation type] occurrence of item (block):

Imagine you are in a library, and you have a list of books arranged on a shelf.

`books = ["Harry Potter", "Lord of the Rings", "Harry Potter", "Sherlock Holmes"]`

Now, you want to find the position of "Harry Potter" in the list.

* Find the first occurrence → The block will return 1 (since "Harry Potter" appears first at position 1).
* Find the last occurrence → The block will return 3 (since "Harry Potter" appears again at position 3)
* Find a book that isn’t in the list → If you search for "Percy Jackson," the block will return 0 (because it doesn't exist in the list).

You can find the first or last occurrence of an element in a given list. To do this, first, select the name of the list in the first field. Then, choose whether you want to find the first or last occurrence of the element. Finally, insert a block containing the name of the element you want to find in the selected list. Also, remember that this block will return 0 if the element is not found in the list

https://github.com/user-attachments/assets/3d6b3ba4-b482-4193-bb29-18334eb534f8

### In list [list name] [operation type] [order by] (block)

Imagine you have a to-do list with tasks you need to complete:

`tasks = ["Buy groceries", "Clean the house", "Pay bills", "Walk the dog"]`

Now, let's say you want to get or remove a task from the list using the Blockly block.

Example 1: Getting a Task from the List
* You use the block to retrieve the first task from the list.
* The block returns: "Buy groceries" (since it’s the first item).

Example 2: Removing a Task from the List
* You use the block to remove the last task from the list.
* "Walk the dog" gets removed.

Updated list: 

`["Buy groceries", "Clean the house", "Pay bills"]`

You can get or remove one or more elements from a given list. To do this, first, select the list you want to work on. In the second slot, choose the type of operation you want to perform on the list. In the third slot, specify the order in which you want to work on the list. Lastly, in the fourth slot, insert a block containing the element you want to search for or remove.

https://github.com/user-attachments/assets/96c9c7cf-8248-40e0-bf2d-71df1b602717

### In list [list name] [operation type] [order by] (block) as (block)

You can use this block to set an object at a defined position in the list or insert a new object into a given list at a specific spot. To do this, first, select the name of the list you want to work on in the first slot. Then, choose the type of operation you want to perform in the second slot. Next, specify the order of the operation in the third slot and enter the position where you want to place the new object in the fourth slot. Finally, enter the name of the element in the last slot

https://github.com/user-attachments/assets/5f00407f-1e28-49c2-a034-ef8670b04bc8

# DICTIONARY

Think of a dictionary as a contact list on your phone. Each person’s name is saved, and next to it, you store their age.

Example in Simple Terms
Let’s say you want to store a person's name and age:

* "name" is the key, and "John" is the value.
* "age" is the key, and 30 is the value.

This means you can ask the dictionary for John's age by looking up the "age" key.

It's like asking:
> "What is John's age?"
> The dictionary answers: 30

### In dictionary (dictionary name) Get value for key [key]
Using this block, you can retrieve the value of a given key in a dictionary. To do this, place the name of an existing dictionary in the first slot and the key associated with the value in the second slot.

https://github.com/user-attachments/assets/04d44919-0920-4bb5-b3e3-9f12bdc41d8b


# Tactigon Skin

Tactigon Skin is a Bluetooth Low Energy wearable device capable of capturing:
- Angles
- Accelerations
- Gyro
- Audio
- Touch interactions such as Tap, Tap and Hold and many more
- Gesture such as up, down, swipe, and many more

Every device is paired with a Docking Station that provides wireless charging feature via a USB C cable.

With the Tactigon Skin connected to Tactigon Shape, **You can bring your ideas to life using simple drag-and-drop coding**. You can create gesture-controlled games, build a smart light you can turn on with a hand gesure or a single tap, or even control a robot just with your hand! It’s a fun and hands-on way to learn how sensors, motion, and programming work together — no advanced coding needed. Whether you’re into tech, design, or just love building cool stuff, this tool lets you explore creativity while learning real STEM skills.

### Gesture

Here we are going to show you how you need to use gestures with the Tactigon Skin device.

**Circle**

<img src="https://github.com/user-attachments/assets/db4ccd0d-1f72-46ae-badd-6f6933a2003a" alt="circle" width="400"/>

**Down**

<img src="https://github.com/user-attachments/assets/8c0ae359-58e4-4d3f-8072-18665bcc666b" alt="down" width="400"/>

**Up**

<img src="https://github.com/user-attachments/assets/e3c540eb-bed7-4a0a-a8ee-3ecea3ba1d10" alt="up" width="400"/>

**Swipe Right**

<img src="https://github.com/user-attachments/assets/bbd3491d-1119-4c81-b144-c7cf71309fdc" alt="swipe left" width="400"/>

**Swipe Left**

<img src="https://github.com/user-attachments/assets/10f373d4-134f-47d5-a8dd-352a9d0cfdea" alt="swipe right" width="400"/>

**Push**

<img src="https://github.com/user-attachments/assets/875c3a59-152f-485f-97aa-8b9e8b336f28" alt="push" width="400"/>

**Pull**

<img src="https://github.com/user-attachments/assets/d2d5d61d-cc22-45e9-8f2c-e7afd1b2e783" alt="pull" width="400"/>

**Swipe**

<img src="https://github.com/user-attachments/assets/f007e5f8-b6fe-42f4-a599-1623ed13478d" alt="swipe" width="400"/>

This block allows you to use various gestures with the Tactigon Skin device. Simply drag the gesture block and select the gesture you want to perform. When you perform the selected gesture, it returns 'true', so you can use it with an 'If' block.

https://github.com/user-attachments/assets/4c1f10f9-989f-4d70-810b-5f341e841c14

### Touch

Here you can see some of our touch gestures and how you can use them.

**Single Tap**

<img src="https://github.com/user-attachments/assets/7ff3ab86-63c8-4583-8cfe-e0487932daff" alt="single tap" width="400"/>

**Tap and Hold**

<img src="https://github.com/user-attachments/assets/eda62e12-2f5c-4ceb-b923-bf14f769e2cd" alt="tap and hold" width="400"/>

This block allows you to use touch gesture. Simply drag the touch block and select the touch you want to perform. When you perform the selected touch, it returns 'true', so you can use it with an 'If' block.

https://github.com/user-attachments/assets/fdadcd89-ee35-47d9-ad66-8518ebaae704

### Angle

This block gives you the angle value when using the Tactigon Skin device. It returns a number, which you can use for calculations or comparisons.


https://github.com/user-attachments/assets/854b2fed-fba6-4843-ae40-408a967a980d

### Gyro
This block gives you the gyro value when using the Tactigon Skin device. It returns a number, which you can use for calculations or comparisons.

https://github.com/user-attachments/assets/c93462ec-5010-4bb6-af02-1310d175ea49

### Voice

The Tactigon Skin device is no longer limited to gestures and other features — we’ve now added speech recognition and more. Here is the detailed guide to the voice features.

### Voice Command

This block is used to analyze speech input from a Tactigon Skin device. You can run your shapes simply by speaking to the device. When using this block, please check the console for further instructions

https://github.com/user-attachments/assets/9eacfa8d-b867-4d58-bd6e-cb0b3c9cc80b

### Record

This function records audio from the Tactigon Skin device while you are speaking and you can provide a file name to save the recorded audio.

https://github.com/user-attachments/assets/2b839ed6-69ee-44d1-bdb3-2a0895acc818

### Play file audio

This is a block that plays an audio file. It takes the filename of the audio file as a parameter and plays it through the computer. Make sure to record an audio or provide a valid audio file.

https://github.com/user-attachments/assets/b7f43829-8d0d-44f9-86c0-b09fa39e1b31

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


# Iron-Boy
## What is Iron-Boy

Iron-Boy is a little robot that comes with built-in movements. Through Shapes we can make him wave, dance and much more. it uses 16 servomotors as its muscles for arm and legs.

![image](https://github.com/user-attachments/assets/54c9462d-f6c0-4e09-a711-a5e4d04cc1fb)




## How to connect Iron-Boy

Here's how to connect the Iron-Boy device with Tactigon Shape.

Check that Iron-Boy is powered and the press the switch on his back.

He will try to stand up on his own.

Next, open the Tactigon Shape app and click on the Iron-Boy icon in the top-right corner.


You will see that our app is searching for the device. Once it is found, you can assign a name and save it.


![image](https://github.com/user-attachments/assets/fa4dc71f-5f8d-411e-a4b6-d4f3c2d209f8)


Now, click 'Start Iron-Boy' to connect to the device. you will see a blue LED on the Iron-Boy board turn on.

The Iron-Boy is ready to go.

![image](https://github.com/user-attachments/assets/568d465f-ab14-4820-aa3e-7cdbe364fe37)


## Iron-Boy commands

![image](https://github.com/user-attachments/assets/fb66ee3f-a1c2-44d9-8e29-bc1aa7e49d37)

In the “edit Shape” page a new menu is available called “IronBoy”.

- Command list, contains all the preconfigured IronBoy movements
- Command” block, send commands directly to IronBoy. Contains the command list and a repetition number

## Possible commands
### ...to walk
- Walk (forward or backwards)
- turn (left or right)
- tiptoe (in all 4 directions)

### ...to say "Hi"
- Wave
- Arm wave
- Bow down
- Clap
- Celebrate

### ...to fight!
- Provoke
- Side kick

### ...to transport small objects
- Pick up ball
- Move ball forward (with object in his hands)
- Drop ball

## Notes
- IronBoy movements need to end before the shape continues its main loop.
- The Shape execution doesn’t stop when clicking the “off” switch if IronBoy is in the middle of a movement.

## Troubleshooting:

- Bluetooth scan failed → reset IronBoy and make sure it’s placed close to your device with no obstruction in between
- “Command Error” → visible during program run, try to send command again
- Repeated “Command error” → Check IronBoy blue LED and status in the IronBoy page, reset if needed
- “IronBoy not configured” → IronBoy configuration file is not found, try disconnecting from device and reconnecting
- Blue LED is on but unresponsive → Stop IronBoy and Start again.



 


# ZION
Zion is a platform designed to help businesses manage and visualize data from their connected devices or systems. It allows you to gather data from sensors, machines, or any smart devices and then display it in a clear, user-friendly way. With Zion, you can track real-time information, analyze trends, and make informed decisions based on the data you collect.

In short, Zion is a powerful tool for businesses to make sense of data from their devices, making operations more efficient and data-driven.

## Why Zion with Tactigon Shape
Here, you can use the Zion platform with our Tactigon shapes. It's time to wake up your creativity with these two platforms. Let's go through our Zion blocks, and then you can connect various devices to our Tactigon shapes and interact with the Zion platform to manage devices. Let us know your creative shapes by creating them and contributing to our project.

### How to login to Zion Cloud

In order to use Zion within Tactigon Shape, you need to have an account on the Zion platform. If you do not know your Zion login credentials or have any issues accessing Zion, please contact a member of our Tactigon crew.

When you are ready to use Zion Cloud, you can follow these guides to log in to Zion. Only then will you be able to see the Zion blocks.

![image](https://github.com/user-attachments/assets/18407020-250d-4fc2-9b8b-4b48d1a025fb)

You will see the login page for the Zion platform. Here, please provide your Zion credentials, which were provided by the Taction crew.

![image](https://github.com/user-attachments/assets/a53242d3-3d7d-42d8-ae55-a4d0505686e3)

Once you successfully log in to the Zion platform, you can see a page similar to this with all the devices.

![image](https://github.com/user-attachments/assets/5c919a1b-121a-412c-a01a-1b2e30eb2acd)


### Get device last telemetry
This block is like asking your smart device: "Hey, what's your latest status?"

You can also see that the device block is already attached to the Zion 'Get Last Telemetry' block. Here, you can select which device you want to use, and the 'filter key' is like asking for just one piece of info instead of everything—like asking, 'Just tell me the battery level,' instead of getting battery, temperature, and location all at once.


https://github.com/user-attachments/assets/5032e8e7-aba1-468f-bf6f-e95d4d96f06b

### Get device attribute

This block is like asking a smart device: "Hey, what settings do you have saved?"

Here, it's asking a device called "NI300_TH" about value or the "alarm_threshold". The "SERVER_SCOPE" means it checks the main settings saved on the server.

Don't forget that you can change the device and attribute name; for example, you can change the device to Braccio and you can fetch the value for the x-axis.

https://github.com/user-attachments/assets/e2e2f7e9-3297-4b74-9d0f-091530ddc17d

### Get device alarm
This block is like asking: "Is my device having any serious problems right now?"

Here, we use the NI300_TH device, and the status is CRITICAL, so here we can get data that is more important. 

https://github.com/user-attachments/assets/06974096-9968-44e6-a12d-2fb2de80d230

The block focuses on CRITICAL (most important) and ACTIVE (happening now) alarms so you don't get overwhelmed with minor or old notifications.

### Update device last telemetry

This block is like changing the current reading of your smart device.

You can update device telemetry data with the Zion update block. In this example we say please update the temperature_zion to 23.5 for NI300_TH device.

https://github.com/user-attachments/assets/b2f74013-339d-472e-9271-fa4f93f4566e

### Update device attribute

This block is like changing the settings or attributes stored on your smart device.

This example shows you that we update an attribute or key for device "N300_TH" by changing values stored in the SERVER. 

So we say, please update "automatic" key as true


https://github.com/user-attachments/assets/ab2b4b8d-e47a-48ce-9d28-f4505c337490

### Update device alarm

This block is like we say "Hey we have a serious problem with this device".

This example shows you that we create an alarm for "test device" by updating the device alarm block.


https://github.com/user-attachments/assets/f9e353db-4cce-4823-a488-74bce78ce78f


# ROS 2 (Robot Operating System)

ROS 2 is a framework designed to help developers build and manage robotic applications. Despite its name, it is not a real operating system like Windows or Linux. Instead, it acts as a communication bridge that allows all the different parts of a robot-like cameras, motors, and AI brains, to talk to each other easily. It provides pre-built libraries and tools so you don't have to write everything from scratch.

In short, ROS 2 is a powerful system that connects a robot's hardware and software together, making it easier to build smart and complex machines.

To make working with ROS 2 even easier, this project uses Vulcanexus. Vulcanexus is a specialized, "all-in-one" distribution of ROS 2 created by eProsima. Normally, setting up ROS 2 can be complicated because you have to manually install and configure many different communication tools. Vulcanexus solves this by coming pre-packaged with the best communication engine (called Fast DDS) and essential development tools ready to use right out of the box.

In short, Vulcanexus is a ready-to-use version of ROS 2 that makes setting up, developing, and running robotic applications faster and much more stable.

## What is a ROS 2 Node?

Imagine you are building a robot with LEGO bricks. In the world of **ROS 2 (Robot Operating System)**, each "brick" is a **Node**.

- One node might control the wheels.
  
- One node might read a sensor.
  
- Our node handles the "Eyes" (the camera).
  

Nodes talk to each other by sending messages on **Topics** (like radio channels). This project is designed to be one "brick" in a larger system, providing vision and intelligence to your robot.

## What does the Camera Tracking Node do?

This project is an AI-powered vision system. It combines two powerful technologies:

1. **MediaPipe AI:** It recognizes your hand and calculates the exact position of your fingers in 3D space.
2. **ArUco Markers:** These are special square patterns (like QR codes) that the camera can identify.

So by combining these two things, when you point your index finger at a specific Marker, the system understands what you are pointing at and sends this information to a specific topic.

---

### Streaming Interface Integration

To make this project more user-friendly, we added a **Web Stream** feature. 
Inside the **Tactigon Shapes** web page, you will find a **Camera Icon**. Clicking it opens a page where you can choose which live feed to watch. One is `/image_raw` which, as the name says, will shows the raw, untouched, feed from the camera. The other live feed combines the raw feed with the marker and index detection, showing colored dots on your hand and green boxes around the detected markers. This is very useful to position the camera and check if the marker or fingers get detected.

---

### Prerequisites

- **Operating System:** Native **Ubuntu** is recommended. However, it is fully compatible with Windows using **WSL2** (Windows Subsystem for Linux), provided you share the USB camera correctly.
- **Docker & Docker Compose:** To run everything in isolated containers.
- **Hardware:** A standard USB webcam or integrated laptop camera.

*(For WSL users only: You must use the `usbipd-win` tool in PowerShell to pass your physical camera from Windows to the WSL environment, for more info about this, check the [Prerequisites](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Getting-Started#windows-subsystem-for-linux-wsl) page in the Tactigon Shape wiki).*

---

### Folder Structure & Technology Stack

The project is integrated inside the main `TACTIGON-SHAPE` directory under the `ros` folder:
```text
TACTIGON-SHAPE/
┣━ 📁 ros/
┃  ┣━ 📁 msgs/                  # Custom ROS 2 message definitions
┃  ┃  ┗━ 📁 camera_tracking_msgs/
┃  ┃     ┣━ 📁 msg/
┃  ┃     ┃  ┣━ 📄 Point2D.msg
┃  ┃     ┃  ┣━ 📄 Marker.msg
┃  ┃     ┃  ┗━ 📄 MarkerList.msg
┃  ┃     ┗━ 📄 CMakeLists.txt & package.xml
┃  ┃
┃  ┗━ 📁 nodes/                 # ROS 2 Nodes source code
┃     ┗━ 📁 camera_tracking/
┃        ┣━ 📁 camera_tracking/
┃        ┃  ┣━ 📄 main.py
┃        ┃  ┣━ 📄 models.py
┃        ┃  ┗━ 📄 node.py
┃        ┗━ 📄 Dockerfile, entrypoint.sh, camera_tracking.json, etc.
┗━ ... (other tactigon-shape files)
```

#### Custom Messages (`msgs/camera_tracking_msgs`)

Standard ROS 2 doesn't have a message type for "Markers". So, we created our own package to describe exactly what the AI sees:

- **`Point2D`**: Represents a single coordinate on the screen.
  - `int32 x`
  - `int32 y`
- **`Marker`**: Represents a detected ArUco square.
  - `uint32 id` (The number inside the ArUco)
  - `Point2D p1, p2, p3, p4` (The 4 corners of the square)
- **`MarkerList`**:
  - `Marker[] markers` (An array of all visible markers)

#### The Node (`nodes/camera_tracking`)

The core of the logic lives here. To build this robust system, we used:

- **OpenCV (`cv2`):** For image processing and drawing the debug elements.
- **ROS 2 `usb_cam` driver:** Chosen over standard drivers because of its excellent support for compressed MJPEG streams, which ensures widespread compatibility and smooth framerates even on WSL/Virtual Machines.
- **Google MediaPipe (Tasks API):** The latest AI engine for hand tracking. We specifically configured the Dockerfile to use Python 3.12 with a locked `numpy < 2.0.0` environment to guarantee stability with MediaPipe's dependencies.

---

### Configuration

You can customize the node's behavior using the `camera_tracking.json` file.

```json
{
    "debug": true,
    "camera_topic": "/image_raw",
    "tracking_topic": "/camera_tracking/image",
    "marker_topic": "/camera_tracking/markers",
    "pointing_topic": "/camera_tracking/pointing",
    "marker_definition": "ARUCO_4X4_100",
    "marker_detection_margin": 50
}
```

With this configuration you can easily remap the inputs/outputs without touching the code.

- **Topics:** Think of these as the "names of the radio stations" where the data is being broadcast.
  
  *Warning: Changing the `camera_topic` from `"/image_raw"` will cause errors.*
  
- **Marker Definition:** Defines the types of markers or QR codes being used.
  
- **Margin (`50`):** Adds a virtual "padding" around the marker. It makes it easier to trigger the interaction even if your finger is slightly outside the physical printed border.
  

---

### ROS Topics (Inputs and Outputs)

| Topic Name | Type | Direction | Description |
| --- | --- | --- | --- |
| `/image_raw` | `sensor_msgs/Image` | **INPUT** | The raw video from the webcam. |
| `/camera_tracking/markers` | `MarkerList` | **OUTPUT** | List of all visible markers and their coordinates. |
| `/camera_tracking/pointing` | `Marker` | **OUTPUT** | Emitted ONLY when the user's index finger is pointing inside a marker area. |
| `/camera_tracking/image` | `sensor_msgs/Image` | **OUTPUT** | The visual debug stream (used by the Web UI). |

---

### Tactigon-Shape ROS2 Message Integration

To allow the main application to understand our new custom messages, we updated the central registry in `tactigon-shape/modules/ros2/models.py`:

```python
# We added our custom types to the system
CameraTrackingMessageTypes = Point2D | Marker | MarkerList

# The main list now includes them
RosMessageTypes = StrMessageTypes | InterfacesMessageTypes | CameraTrackingMessageTypes 

def get_message_type_by_name(name: str) -> RosMessageTypes:
    type_index =[t.__name__ for t in RosMessageTypes.__args__].index(name)    
    return RosMessageTypes.__args__[type_index]
```

**Why did we do this?** 
The web interface talks to the Python backend using strings (text). This function acts as a translator: if the web UI requests to listen to "Marker", this code translates the string into the actual Python Class, allowing the ROS 2 system to subscribe to our custom topics correctly.

---
### The On Topic Block (Subscribe)
The On topic block is an "Event Listener." It waits for a specific message to arrive from the ROS 2 network before triggering an action.

#### How does it works:
- Topic & Type: You define the "channel" (Topic) to listen to and the message format (Type).
- Payload: When a message arrives, the block stores all its data into a dictionary variable called the payload (JSON).
- Extraction: You use the "Get item" block to pick specific values from the payload and save them into variables for your program.

### Example Exercise: Controlling a Robotic Arm

To show the true power of this system, we created a shape macro that controls a robotic arm.

<img width="1200" alt="stitched-image-3" src="https://github.com/user-attachments/assets/c0fd1a72-6d3c-4a00-b0ed-e15dedc14a28" />

#### The Core Logic (State Machine)

The goal of this exercise is to make the robot move objects between a right and left position, controlled entirely by your finger.

The robot operates using a simple **State Machine** based on a variable called `holding`

1. The arm starts in an empty state (`holding` = `false`).
  
2. We point at a marker (id0 = Right, id1 = Left) to tell the robot where to pick up an object.
  
3. Once picked up, the robot switches to the full state (`holding` = `true`).
  
4. We point at a marker again (0 or 1) to tell the robot where to drop the object.
  
5. After dropping it, the state goes back to empty (`holding` = `false`), and the cycle repeats.
  

#### Macro-Blocks Breakdown

Looking at the full shape, we can divide the program into three main blocks:

##### 1. Setup Block (Initialization)

When the program starts, this block prepares the robot. It opens the gripper, moves the arm to a safe "home" position (x: 0, y: 10, z: 5), closes the gripper, and sets the starting state: `holding` = `false`.

##### 2. The ROS Listener Block (On topic)

This block is the bridge between our AI Camera Node and the Robot.

- It constantly listens to the `/camera_tracking/pointing` topic.
  
- When you point at a marker, it receives the message payload, which should be something like this:
  

```json
   {
       'id': 0,
       'p1': camera_tracking_msgs.msg.Point2D(x=218, y=199),
       'p2': camera_tracking_msgs.msg.Point2D(x=172, y=201),
       'p3': camera_tracking_msgs.msg.Point2D(x=174, y=156),
       'p4': camera_tracking_msgs.msg.Point2D(x=220, y=156)
   }
```

- It extracts the id of the marker (e.g., 0 or 1) and saves it into a variable called `marker_pointed_id`.

##### 3. The Main Loop Block (Action)

This block runs continuously and executes actions based on the `holding` state and the `marker_pointed_id`.

- **Phase A - Picking up (if not `holding`):**  
  If the hand is empty and the user points at Marker 0, the robot moves to the right coordinates (-200, 50, 0), grabs the object, and returns to the home position. It then sets `holding`= true. (The same happens for Marker 1 on the left, with the opposite X coordinates).
  
- **Phase B - Dropping (else if `holding`):**  
  If the hand is holding something and the user points at Marker 0, the robot moves to the right, opens the gripper to drop the object, and goes back home. It then sets `holding` = `false`. (The same happens for Marker 1 on the left, with the opposite X coordinates).
  

**Note:**  
After every pickup or drop action, the program sets `marker_pointed_id` to 999. This is a "dummy" value used to reset the memory. It prevents the robot from getting stuck in an infinite loop of repeating the same action.

Here's a quick video of the exercise working:

https://github.com/user-attachments/assets/098b3e01-dd7f-48f9-9087-6b9501976a54

## The Publish Block

The **Publish** block is the tool that allows your program to "talk" to the rest of the robotic world.

- **Topic (Channel):** Think of a topic as a radio station (e.g., `/test`). The block broadcasts on that frequency. Anyone "tuned in" to that specific name will receive the information.
  
- **Message Type:** This defines *what* kind of data we are sending. In this exercise, we use a **String**, which is simply a piece of text.
  
- **Data (Content):** This is the actual message being sent (e.g., `"Hello World!"`).

<img width="609" height="446" alt="Screenshot 2026-05-07 102845" src="https://github.com/user-attachments/assets/f6376704-d13a-41dd-986c-ce91401be87d" />

---

### How to subscribe to the topic:

Since we need to use Vulcanexus/ROS2 we have two choices to activate the environment:

#### 1. Docker (Quick & Easy)

To see the messages being sent by your blocks, open a terminal on your PC and enter this command:

```bash
docker exec -it tactigon-shapes bash
```

You can skip the Full Installation and go to the environment activation.

#### 2. Full Guide & Installation (Longer but works everywhere on the PC)

If you want to replicate this environment on your local PC without using Docker, you need to install **Vulcanexus Jazzy** (based on ROS 2).

- **Official Guide Link:** [Vulcanexus Installation](https://docs.vulcanexus.org/en/latest/rst/installation/linux_binary_installation.html) (if you use a different version like `Kilted` or `Humble` remember to replace the name during the installation)

---

#### Activate the Vulcanexus environment

Once you installed Vulcanexus you'll need to Activate ROS2 and subscibe to the topic:

1. Activate ROS 2:
  
  ```bash
  source /opt/vulcanexus/jazzy/setup.bash
  ```
  
2. If you have to listen to **custom** messages *(like with camera_tracking)* you **must** build your packages with `colcon` and source the message definition:
  
  ```bash
  # Example
  colcon build --packages-select camera_tracking_msgs
  
  source install/setup.bash
  ```
  
3. Start Listening (Subscribe):
  
  ```bash
  ros2 topic echo /test
  ```
  
4. Now you're listening to the `/test` topic, run the exercise on Shape to see the messages appear in your terminal.

## ROS 2 Discovery Blocks

The Discovery Blocks allow users to inspect and synchronize with the ROS 2 network in real-time. These blocks use an **asynchronous background cache** that updates every 20ms, ensuring that your program never freezes while waiting for network information.

### 1. ROS 2 Network is Ready?

- **Function:** This block checks if the ROS 2 network has successfully discovered 
  external entities (like a camera container or a robot driver). It 
  distinguishes between internal system entities and external ones.
  
- **Return Value:** **Boolean** (True or False).
  
- **Logic & Fail-safe:**
  
  - It returns False as long as only the default internal entities (e.g., ShapeNode, /rosout) are detected.
    
  - It returns True as soon as at least one external node or topic is discovered.
    
  - **Timeout:** If no external entities are found after **5 seconds**, the block will force a True result. This is a safety feature to prevent the program from getting stuck in an infinite loop if a sensor is offline.
    
- **Usage:** Place this block inside a While loop at the beginning of your **Setup** block. This ensures your script waits for the hardware to connect before proceeding.

### 2. List ROS 2 Topics

- **Function:** This block queries the background cache and returns a list of all 
  currently active communication channels and their respective message 
  types.
  
- **Return Value:** **Array of Arrays** [[Topic1, TypeA], [Topic2, TypeB], ...]
  
- **Real-time Updates:** Because the discovery process runs continuously in the background, this list updates automatically. If a new node starts publishing while your program is running, the new topic will appear in the list almost instantly.
  
- **Usage:** Use this to verify that sensors or nodes are successfully broadcasting data.

### 3. List ROS 2 Nodes

- **Function:** This block retrieves the names of all active processes (nodes) currently connected to the ROS 2 graph.
  
- **Return Value:** **Array of Strings** (e.g., ['CameraTrackingNode', 'web_video_server', 'ShapeNode']).
  
- **Real-time Updates:** Just like with the Topics block, the discovery block runs in the background, updating the list of active nodes immediately.
  
- **Usage:** Use this to confirm that your custom nodes or external drivers have fully joined the network.

## Adding Nodes From Shape

This section provides a comprehensive overview of creating, configuring, and deploying custom ROS 2 nodes within the Tactigon-Shape ecosystem using Docker.

### Package Folder Structure

In ROS 2 (Python), the directory structure is strictly defined. To create a package named `my_package`, follow this exact layout:

```text
tactigon-shape/                          # Project Root
┗━ 📁 tactigon_shapes/
   ┗━ 📁 modules/
      ┗━ 📁 ros2/
         ┗━ 📁 packages/               # Container for all custom ROS 2 packages
            ┗━ 📁 my_package/         # Your specific package folder
               ┣━ 📄 package.xml      # Metadata and dependencies
               ┣━ 📄 setup.py         # Installation instructions for Python/ROS
               ┣━ 📄 setup.cfg        # Configuration for script executables
               ┣━ 📄 config.yaml      # Yaml configuration file
               ┣━ 📁 resource/
               ┃  ┗━ 📄 my_package   # Empty file (marker for the colcon build system)
               ┗━ 📁 my_package/      # Internal Source folder (must match package name)
                  ┣━ 📄 __init__.py  # Empty file (Python package marker)
                  ┗━ 📄 my_node.py   # THE MAIN PYTHON SOURCE CODE
```

---

### Configuration File Templates

#### `package.xml`

Defines the dependencies. Without these, the node will fail to communicate with other components.

```xml
<?xml version="1.0"?>
<package format="3">
  <name>my_package</name>     <!-- MUST be the same name of your package -->
  <version>0.0.0</version>
  <description>Custom ROS 2 node for Tactigon Shape</description>
  <maintainer email="dev@nextind.eu">Developer</maintainer>
  <license>TODO: License declaration</license>

  <depend>rclpy</depend>      <!-- ROS 2 Python Library -->
  <depend>std_msgs</depend>   <!-- Standard message types (String, Int, etc) -->

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

#### `setup.py`

The "bridge" that maps the command-line name to your Python script.

```python
from setuptools import find_packages, setup

package_name = 'my_package' # MUST be the same name of your package

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(include=[package_name, package_name + '.*']),
    data_files=[
        ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    entry_points={
        'console_scripts': [
            'my_node = my_package.my_node:main', # COMMAND_NAME = FOLDER.FILE:FUNCTION
        ],
    },
)
```

#### `setup.cfg` (change "my_package" with you package's name)

```cfg
[develop]
script_dir=$base/lib/my_package
[install]
install_scripts=$base/lib/my_package
```
#### `config.yaml`

```yaml
# Example
my_node:
  ros__parameters:
    default_value: 1
```

---

### The "Brain": Python Node Logic (`my_node.py`)

This template demonstrates a **Reactive Node**: it listens for commands from Shape and publishes a response.

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node') # Node name registered in the ROS graph

        # PUBLISHER: The node sends data here
        self.publisher_ = self.create_publisher(String, '/my_topic', 10)

        # SUBSCRIBER: The node listens to Shape commands here
        self.subscription = self.create_subscription(
            String, 
            '/shape_command', 
            self.listener_callback, 
            10)

    def listener_callback(self, msg):
        """This function executes whenever Shape publishes a message"""
        command = msg.data.lower()
        response = String()

        if command == "on":
            response.data = "SYSTEM ACTIVATED: Engines Ready"
        elif command == "off":
            response.data = "SYSTEM DEACTIVATED: Standby"
        else:
            response.data = f"Received: {command}. Waiting for valid command..."

        self.publisher_.publish(response) # Send the response back to Shape

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node) # Keeps the node alive and spinning
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

### Dockerfile Modifications

For Shape to "see" and execute your node, the package must be compiled **during the Docker image build process**.

**Key adjustments in your Dockerfile:**

```dockerfile
# 1. Copy your custom package into the container BEFORE the build
COPY tactigon_shapes/modules/ros2/packages/my_package /app/my_package

# 2. Run the ROS build (colcon). Sourcing the base ROS environment is mandatory.
RUN source /opt/vulcanexus/jazzy/setup.bash && colcon build

# 3. The final CMD must source the local 'install' folder to register your package
CMD ["/bin/bash", "-c", "source /app/install/setup.bash && exec python3 -m tactigon_shapes ..."]
```

---

### Shape UI Configuration

Before using the blocks, you must register the node in the "ROS 2" dialog (⌘ symbol):

1. Click **"Add ROS 2 Node"**.
2. **ROS 2 Package:** Enter the exact package name (`my_package`).
3. **ROS 2 Node:** Enter the executable name defined in `setup.py` (`my_node`).
4. **Parameter file (.yaml):** Select the `config.yaml` you wrote before.
  
---

### Example Exercise

<img width="1044" height="969" alt="Screenshot 2026-05-07 173017" src="https://github.com/user-attachments/assets/253cddd3-000c-436b-9bac-e9cc892196e5" />

The program shown in the screenshot implements a **Cyclic State Machine** between the Shape frontend and the ROS 2 backend.

#### A. Setup Block

- Initializes a local variable `ON` to `false`.
- **ros2 run block:** This is the trigger. It tells the Shape backend to execute the command `ros2 run my_package my_node`. Without this, the Python node remains dormant.

#### B. Event Block (On Topic)

- Asynchronously listens to the topic `/my_topic` (the node's output).
- Whenever the Python node publishes data, Shape captures it and displays it in the **Debug** console via the `payload` variable.

#### C. Loop Block (Main Logic)

The loop creates a toggling mechanism:

1. **OFF State (if not ON):** Publishes the string `"off"` to `/shape_command` exactly **50 times**. It then toggles the `ON` variable to `true`.
2. **ON State (else if ON):** Publishes the string `"on"` to `/shape_command` exactly **50 times**, then resets `ON` to `false`.
3. **Result:** This creates a continuous test where the Python node receives bursts of commands, processes them, and sends confirmation messages back to Shape's debug window.

# How to run Tactigon Shapes using Docker

### Prerequisites

Make sure you have the following requirements:

- Linux environment (Tested on Ubuntu 24.04)
- [Docker](https://docs.docker.com/get-docker/)

![Pasted image](https://github.com/user-attachments/assets/da45b383-8fb1-4045-b1f0-aae3a696fcf2)

### Setup Instructions

We have created a file named docker-setup.sh - (Linux, macOS) to configure everything for you.

1. **Make the script executable**

   Go to the project root and open the project with the terminal, then follow this command to make the script file an executable file:

   ```bash
    chmod +x docker-setup.sh
   ```
![Screenshot from 2025-06-30 15-02-41](https://github.com/user-attachments/assets/a605aa0e-d94b-4cc9-ab87-9be959d9d86b)

2. **Run the script from the graphical session**

   ```bash
    ./docker-setup.sh
   ```
![Screenshot from 2025-06-30 15-03-21](https://github.com/user-attachments/assets/6d467966-5f40-4561-8c94-0d54c6512aec)

3. **Wait till the building process and run the Docker Container**

4. **Final output**
    
    Once the container is up and running, you will see a URL in the terminal output. Open this URL in your browser to use the Tactigon Shape application.
# MQTT Communication with Tactigon Shape
Tactigon Shape supports communication through the MQTT (Message Queuing Telemetry Transport) protocol. MQTT is a lightweight messaging protocol used to enable communication between devices, applications, and services.

In an MQTT communication system, messages are exchanged through an MQTT broker.

The topic identifies the channel through which messages are exchanged. For example, a message published on the tactigon/test topic can be received by any client subscribed to the same topic.

Tactigon Shape can act both as a Publisher, when sending messages, and as a Subscriber, when receiving messages. Communication can therefore take place in both directions:

> Tactigon Shape → MQTT Broker → MQTTX

or:

> MQTTX → MQTT Broker → Tactigon Shape

To manage these two operations, Tactigon Shape provides specific Blockly blocks, which are described in the following sections.
## Message Reception Block:
<img width="539" height="118" alt="Screenshot from 2026-08-25 14-07-08" src="https://github.com/user-attachments/assets/b068dad9-c77d-4ac8-8778-26d402f4c5ac" />

This is the MQTT message reception block. It allows Tactigon Shape to listen for incoming messages on a specific MQTT topic. When a message is received, the blocks inside do are executed.
### How are its fields structured?
* Topic field: Enter the name of the MQTT topic from which you want to receive messages, for example "tactigon/test".
* payload field: Represents the content of the received MQTT message. The payload can contain a value, text, or structured data such as a JSON object.
* do section: Contains the blocks that must be executed when a message is received. For example, you can use Get item to extract a specific value from the received data or use if/else blocks to perform threshold checks.

## Message Publication Block:
<img width="297" height="110" alt="Screenshot from 2026-08-25 14-07-21" src="https://github.com/user-attachments/assets/bcd4c028-2445-4665-a15f-c20fc5929884" />

This is the MQTT message publication block. It allows Tactigon Shape to send data to other MQTT clients or services through a specific MQTT topic.

### How are its fields structured?
* publish payload field: Contains the data that will be sent. It can be a value, a variable, a dictionary, or JSON data. If a dictionary containing key/value pairs must be sent as JSON, it can be converted using the appropriate JSON block, such as jsonify.
* on topic field: Specifies the MQTT topic to which the message is published, for example "shape/input" or "zion/data".

## MQTTX 
MQTTX is an MQTT client that allows users to connect to an MQTT broker and easily test communication between different devices, applications, and services.

With MQTTX, it is possible to:
* create a connection to an MQTT broker;
* Subscribe to a topic;
* Publish messages to a topic;
* view received messages;
* check the content of the payload.

MQTTX can therefore be used as a testing tool to verify MQTT communication with Tactigon Shape.
### MQTTX Installation
MQTTX is available for Linux, Windows, and macOS.
To download MQTTX, use the official website:
[Download MQTTX](https://mqttx.app/downloads)

After installing MQTTX, start the application.
### Starting MQTTX on Linux
On Linux, MQTTX can be started from the terminal using:
`mqttx`

if MQTTX does not start correctly with mqttx, use `mqttx --ozone-platform=x11` to force the application to use X11.

Once MQTTX is open, proceed with the connection configuration.

### Connection Configuration
Create a new MQTT connection and enter the following parameters:

* Name: standard
* Host: mqtt://broker.emqx.io
* Port: 1883

After entering these parameters, the connection to the broker can be established.

For more detailed information on how to connect to an MQTT broker and Subscribe/Publish to MQTT topics, refer to the official [MQTTX documentation](https://mqttx.app/docs).

## MQTT Broker
To allow MQTTX and Tactigon Shape to exchange messages, an MQTT broker is required.

The broker is the component that receives messages published by clients and forwards them to clients that are subscribed to the corresponding topic.

The broker therefore acts as an intermediary between the different MQTT clients.

## Online and Local Brokers
An MQTT broker can be used in two main ways:

### Online Broker
The broker runs on a server that is accessible through the Internet. In this case, there is no need to install the broker on your computer.

There are several services that provide public MQTT brokers or free plans for development and testing. An example used in this guide is:

[Broker EMQX](https://www.emqx.com/en/downloads?utm_source=chatgpt.com)

### Local Broker
Alternatively, a broker can be run directly on your computer or on a server within your local network. In this case, the broker does not depend on an external MQTT service.

For example, EMQX can be run using Docker and the standard MQTT port can be used: 1883

The choice between an online and a local broker depends on the requirements of the project. An online broker is particularly convenient for exercises and quick tests, while a local broker provides greater control over the communication environment.

>**Note:** When using a public MQTT broker, published messages may be accessible to other users. For this reason, public brokers should not be used for sensitive data or confidential information. The `broker.emqx.io` broker used in this guide is intended for testing and development purposes.

## Start Tactigon Shape
Before starting Shape, check whether the Docker containers are running.

Open a terminal and run:
* docker ps

If the containers are not running, navigate to the project folder:
* ~/Downloads/Tactigon-Shape

Start the containers:
* docker compose up -d

Check the containers again:
* docker ps

The list should contain the Shape service and, if configured in the project, the EMQX broker. For example:
* emqx-enterprise
* tactigon-shapes

Open a web browser and go to:
* http://localhost:5123

Open the Edit section to access the Blockly workspace.

## Exercise 1 — Shape → MQTTX
Objective: Publish a message from Tactigon Shape and receive it in MQTTX.
1. Configure MQTTX
In MQTTX, subscribe to the following topic: shape/test

2. Configure Tactigon Shape
Create a program in Tactigon Shape that:
 * Connects to the MQTT broker.
 * Publishes a message to the shape/test topic.
 * Uses the following payload: "Hello from Zion"

3. Test
Run the program in Tactigon Shape.
MQTTX should receive the following message:
 * Topic: shape/test
 * payload: Hello from Zion

<img width="499" height="243" alt="Screenshot from 2026-08-24 11-16-17" src="https://github.com/user-attachments/assets/c92186c4-8e9b-4474-83a7-2c25bf322adf" />

<img width="883" height="306" alt="Screenshot from 2026-08-24 11-17-37" src="https://github.com/user-attachments/assets/9ce54cff-6f5d-49a4-afc5-67d1e8ce2bdc" />

## Exercise 2 — MQTTX → Shape

Objective: Publish a message from MQTTX and receive it in Tactigon Shape.
1) Configure Tactigon Shape
Configure Tactigon Shape to subscribe to the following topic: shape/input
When a message is received, use a Debug block to display the payload.

2. Configure MQTTX
Publish a message to: shape/input
Use the following payload: "Temperatura": 40

3. Test
Publish the message from MQTTX.
Tactigon Shape should receive the message and display the payload in the Debug block: "Temperatura": 40


<img width="692" height="170" alt="Screenshot from 2026-08-24 11-50-40" src="https://github.com/user-attachments/assets/734fd6b6-8c1b-4cef-a319-364eff33047f" />



<img width="1131" height="138" alt="Screenshot from 2026-08-24 11-49-56" src="https://github.com/user-attachments/assets/8f47e4f0-1e45-4890-8945-646d558ffef2" />








