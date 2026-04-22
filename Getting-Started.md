# Prerequisites

In order to use Tactigon Shapes, the following prerequisites need to be observed:

## Linux

To set the required tools on your system, follow the steps below:
- Hardware
  - CPU with AVX/FMA support
  - 8 Gb RAM
  - 32 Gb disk space
  - Bluetooth Low Energy (BLE): 5.0 minimum (5.3 reccomended)

- Software
  - Ubuntu 24.04
  - Docker Linux

## Windows Subsystem for Linux (WSL)

If you want to use WSL you can but first you need to pass the Bluetooth controller from Windows to WSL, as it does not natively support hardware Bluetooth access.

### 1. Windows Host Configuration

Install the tools necessary to share USB devices with the WSL guest.

1. **Install usbipd-win**:
  Run in **PowerShell** (Administrator):
  
  ```powershell
  winget install --interactive --exact dorssel.usbipd-win
  ```
  
2. **Reboot**: Restart your PC to initialize the service.
3. **Verify**: Run `usbipd` in PowerShell to confirm the installation.

### 2. WSL Guest Configuration (Linux)

Install the Bluetooth stack (BlueZ) and USB utilities within your WSL distribution.

1. **Update system**:
  
  ```bash
  sudo apt update && sudo apt upgrade -y
  ```
  
2. **Install dependencies**:
  
  ```bash
  sudo apt install -y linux-tools-generic hwdata bluez bluetooth
  ```
  
3. **Permissions (Optional)**:
  Grant your user control over Bluetooth devices:
  
  ```bash
  sudo usermod -aG bluetooth $USER
  ```
  

### 3. Device Attachment

Identify and bridge your physical adapter to WSL.

1. **Identify BUSID**:
  In PowerShell (Admin):
  
  ```powershell
  usbipd list
  ```
  
  *Note the BUSID for the Bluetooth adapter (e.g., `2-14`).*
  
2. **Bind the device**:
  Authorized the device for sharing (required once):
  
  ```powershell
  usbipd bind --busid <BUSID>
  ```
  
3. **Attach to WSL**:
  Pass the device to the Linux environment:
  
  ```powershell
  usbipd attach --wsl --busid <BUSID>
  ```
  
  *If it fails, try turning off Bluetooth in the Windows system settings first.*
  
4. **Detach**:
  To return the device to Windows:
  
  ```powershell
  usbipd detach --busid <BUSID>
  ```
  
  You will have to attach and detach the controller everytime you want to use the Bluetooth in Windows or in WSL.  
  

### 4. Hardware Verification (WSL)

Confirm the adapter is active within the WSL terminal.

- Run `hciconfig -a`.
  
- If the status is **DOWN**, run: `sudo hciconfig hci0 up`.
  
- Correct status: **UP RUNNING**.


## Install Tactigon Shapes
To install Tactigon Shapes you need to:
- Visit the repository and clone it
- Copy `.xprofile` file into your home folder
```
mv .xprofile ~/
```
- Open terminal in the same folder as where you saved `docker-compose.yml` and run 
```
docker compose up -d
```

## Start Tactigon Shapes 
Tactigon Shapes is set to auto start in your docker environment. Just visit the address `http://0.0.0.0:5123` to see the UI.

Follow the prompts to connect to your Tactigon Skin device and start using the Shapes interface.

![chrome_GBrADG4C6r](https://github.com/user-attachments/assets/30107a15-e4ca-424d-80c2-bca73e3c0370)
---

## Using Tactigon Shapes

Using Shapes is like building with LEGO bricks, you drag, drop, and connect pieces to create something functional. This section guides you step-by-step on how to use shapes.

Once you are on the Shape interface, you can see some of our example shapes, such as Powerpoint, Braccio voice, and so on. On the left side, you will see all your shapes, and on the right side, you can see a snapshot of your shape.

![chrome_0Pi7DpjX6l](https://github.com/user-attachments/assets/0bb63989-c89a-4e04-9067-00f585e86e09)


## How to use Shapes


### Creating a New Shape:
1. Click **Add Shape**.
2. Enter a unique shape name and description.
3. Add the shape to open the editing workspace.
4. Drag blocks from the left pane to the workspace to build your logic.
5. Click **Save** to save your shape.

https://github.com/user-attachments/assets/236e746c-a9f9-4f51-833e-472dd02bc227


### Editing an Existing Shape:
1. Select a shape from the homepage.
2. Click **Edit Code** to modify the shape.
3. Save your changes after editing.

Think of blocks like puzzle pieces. This means you can now connect them by dragging one block and placing it under or inside another block. However, ensure that your shapes snap together; otherwise, the program will not execute.

https://github.com/user-attachments/assets/f00c5e2a-0cc2-4bfc-b50b-51d4f147f755

### Run Your First Shape
- When you are done building, click the toggle button to see what your program does.
- You will see a page with both your shape and the terminal with the output.

https://github.com/user-attachments/assets/a1450158-5b35-4e3e-aeb9-6cf5b2f47f26

### Deleting a Shape:
- Click the **bin** icon next to the shape name to delete it.
  
![image](https://github.com/user-attachments/assets/7105f02f-e345-4081-84d2-3ff5dff262bc)

### How to run our Tactigon Shapes:
We’re diving into how you can control PowerPoint presentations with just a few simple gestures. Let’s get started!

First things first, make sure your TSkin is connected to the Tactigon Shapes app. You’ll know it’s connected when you see the battery percentage and the Bluetooth icon in white. If it’s gray, you’re not connected yet. On the left panel, you’ll find our default shapes, plus a couple of extras we’ve added to show off the possibilities.
Now, let’s talk about PowerPoint control. 

Here’s how it works: When you tap and hold, it toggles the presentation into full-screen mode. A single tap takes you to the previous slide, and a twist gesture moves you to the next slide. It’s super intuitive and easy to use.
I’ve got a basic PowerPoint open with a few slides. I’ll open the Tactigon Shapes app, click the toggle icon to start the program, and you’ll see both your shape and the output on the same screen.

Now, I’ll wear the TSkin and open the PowerPoint app. Watch this—tap and hold, the presentation goes full screen. if you want to move to the next slide, do twist gesture. Need to go back? A single tap does the trick. 

Ater your presentation, don’t forget to stop the program after your awesome presentation.

https://github.com/user-attachments/assets/62b4bb7d-c922-421f-8bdd-c856ba587669
