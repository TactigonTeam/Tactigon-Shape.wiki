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
