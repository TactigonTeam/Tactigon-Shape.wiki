## Variables

### Exercise 1: Creating a Variable
Can you create a variable named "age" and set its value to 10? Then, print the value of the variable on the screen.


### Exercise 2: Changing a Variable's Value
Suppose you have a variable called "score", and its initial value is 5. Can you update it to 15 and then display the new value?


### Exercise 3: Performing Math with Variables

Create two variables, "num1" and "num2", and assign them the values 8 and 12, respectively. Then, create a third variable, "total", that stores the sum of these two numbers. Finally, print the value of "total".

### Exercise 4: Multiplication with Variables

A shop sells one apple for 3 coins. Create a variable "applePrice" and set it to 3. Then, create another variable "totalCost" and set it to the price of 4 apples (by multiplying applePrice by 4). Print "totalCost".

### Exercise 5: Swapping Two Variables

You have two variables, "x" (set to 5) and "y" (set to 10). Can you swap their values so that "x" becomes 10 and "y" becomes 5? Print both variables to verify the swap.


## Loops

### Exercise 1: Sum of List Elements

Create a Blockly program that calculates the sum of all numbers in a given list.

Expected Result:

* Input: [5, 10, 15, 20]
* Output: 50

Hints:

* Use create list with to define the list.
* Use a for each item in list loop to iterate.
* Use a variable (sum) to accumulate the total.


### Exercise 2: Find Maximum Value in a List

Write a Blockly program that finds the largest number in a list.

Expected Result:

* Input: [12, 45, 7, 32, 9]
* Output: 45

Hints:

* Initialize a variable (max) with the first element.
* Loop through the list and compare each element with max.
* Update max if a larger number is found.


### Exercise 3: Reverse a List

Create a Blockly program that reverses the order of elements in a list.

Expected Result:

* Input: ["A", "B", "C", "D"]
* Output: ["D", "C", "B", "A"]

Hints:

* Use an empty list (reversed_list).
* Loop from the end of the original list and append elements to reversed_list.

### Exercise 4: Count Even Numbers

Write a Blockly program that counts how many even numbers are in a list.

Expected Result:

* Input: [3, 8, 12, 7, 4]
* Output: 3 (since 8, 12, and 4 are even)

Hints:

* Use a counter variable (even_count).
* Check each number using if (number % 2 == 0)


### Exercise 5: Remove Duplicates from a List

Create a Blockly program that removes duplicate values from a list.

Expected Result:

* Input: [5, 2, 5, 8, 2]
* Output: [5, 2, 8]

Hints:

* Use an empty list (unique_list).
* For each item, check if it’s already in unique_list before adding.

## Zion

Prerequisites

1. Please make sure to log in to the Zion platform before starting any exercises related to Zion.
   - You can follow this link for a step-by-step guide on [How to Log in to Zion](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Docs#how-to-login-to-zion-cloud) 
2. You have to connect with the Braccio device [How to connect the Braccio device](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Docs#braccio)

### Exercise 1: Get device's last telemetry data

You need to have the Ultrasonic Distance Level Sensor for this exercise. Make sure that this sensor is connected to Zion via the gateway. If you have any questions, please contact one of our Tactigon crew members.

1. Get **distance** value from the **NI310_UDL**.
2. Get the value and store it in a variable
3. Check if the **distance** is **less than 100**. If so, please print **'Anomaly Detected!!!'** in the console.

Hints:

* Use [get device last telemetry block](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Docs#get-device-last-telemetry) from Zion Api category
* Select the right device. In this exercise, you can select the NI310_UDL device
* To test, you can place one of the objects very close to the Ultrasonic Distance Level Sensor.

![image](https://github.com/user-attachments/assets/98764469-7b5d-47f1-9921-ca718a04872b)


https://github.com/user-attachments/assets/42255a8a-24a1-4aeb-a6e5-75289d18a97c


### Exercise 2: Update device's last telemetry data

Now let’s move on to a very interesting exercise. Your goal is to send some data to Zion — easy peasy!

For this exercise, you'll need our Braccio device.

The overall goal of this function is to send a move command to the Braccio, and once the arm moves, it sends telemetry data to Zion to update the status of the device (moving or not).

As you can see, there's a Move block that controls the Braccio's movement. While the Braccio is moving, you can send data to Zion — for example, setting  **movement** to true. But as soon as Braccio is stopped, you need to make another request to Zion by setting  **movement** to false.

You can use following blocks related to Braccio but for this exercise, you can use Move block

![image](https://github.com/user-attachments/assets/50ea9f94-1e78-452b-8534-57a9bd46a729)

https://github.com/user-attachments/assets/1e269973-e608-44e0-9318-f84d1dfc19c0

Solution

![image](https://github.com/user-attachments/assets/cb6d8771-e9b2-477e-8c49-e05a60915b1f)

### Exercise 3: Get device's attribute data

It's time to retrieve some attribute data from a specific device. Let's use Tiltmeter for this exercise.  

As you can see, we have attributes like angle_x, angle_y, and angle_z. Your goal is to fetch these attributes and print them to the console.

![image](https://github.com/user-attachments/assets/797fdda1-a55d-4488-9b01-9c6e3d033fac)

**In this example, your output should be x = -0.68, y = -89.14 and z = 0.51**
 
![image](https://github.com/user-attachments/assets/8e7e1677-6607-41a0-af3e-1691a8e14e6c)

Hints:

* Use [get device attribute block](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Docs#get-device-attribute) from Zion Api category
* Select the right device. In this exercise, you can select the NI320_TILT_1device 
* To test, you can check the current values for angle_x, angle_y, and angle_z in the Zion web application and compare the values with the console or output. (change the position of the Tiltmeter so you can see different output)


https://github.com/user-attachments/assets/30a2fa05-e13b-4da0-b2a1-2c1f7af5bce7

Soluttion


![image](https://github.com/user-attachments/assets/65080fa4-f2b5-4d64-a948-b03494c4b236)


### Exercise 4: Update the device's attribute data 

Now, let’s say that for every movement of the Braccio device, we want to update all the values — x, y, and z.

The reason for this is simple: by constantly updating these values, we always have the latest position of the Braccio, and we know exactly where it is at any given moment.

For this exercise, you'll need our Braccio device.

As we mentioned in Exercise 1, when you move the Braccio device, you can send all the values related to position, for example, the value_x, value_y, and value_z values. 

![image](https://github.com/user-attachments/assets/687e1df5-eeb9-4132-8154-b5c61a4e98aa)


As you can see, there's a Move block that controls the Braccio's movement. You pass some numbers or values to the Braccio to define its motion, right?

While the Braccio is moving, you can also send data to Zion — for example:
value_x = 50, value_y = 50, value_z = 20.

This is a great exercise to both control the Braccio and update attribute data with new values.


https://github.com/user-attachments/assets/db0b5c0f-9392-4c6f-9169-5c0e539e4e9f


### Exercise 5: Check the alarm status of a device 

Now, let's move on to alarms. Suppose we have some sensors that measure certain conditions. In this case, we can use the Get Alarm Device block to check if there's an alarm or not.

In this exercise, you can select any device you want and use it, and you can use the [Is Empry block](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Docs#is-empty) to check whether an alarm is triggered.

Hints:

* You can use one of our sensors. For example, we have the Ultrasonic Distance Level sensor to measure distance. Use the Zion web app to configure alarm settings.
* To test, you need to check if the response array is empty. If it's not empty, it means we have a bomb.


https://github.com/user-attachments/assets/c59e19b9-fd74-4fc1-aad2-4df1768bed7b


### Exercise 6: Update the alarm status of a device 

Now, let's say we want to send or trigger an alarm. You can use the Create or Update Alarm Device block. Select the device you want to send the alarm from and set the alarm status.

Once you send the alarm, you'll be able to view it through the Zion web app.

![image](https://github.com/user-attachments/assets/663d03b2-657a-40e1-862d-4b54e75fe94b)


https://github.com/user-attachments/assets/f0bf208c-c242-42a4-a34b-d364c1262665


## Final Project

It's time to get your hands on some real tasks! Let's create a simple project that uses all the blocks we've discussed so far.

1. Create a new shape with a meaningful name and description.
2. Check if there are any alarms from the Ultrasonic Distance Level sensor.

Let’s use the Ultrasonic Distance Level sensor to trigger an alarm. Set up a rule that if the distance is less than 100, an alarm will be triggered.

3. Once an alarm is triggered, send a command to the Braccio to move an object from one place to another.

You’ll need to send the last telemetry data, setting movement to true. After the Braccio has moved, set **movement** back to false.
Also, be sure to update the x, y, and z attributes with the current values.

4. Once an alarm is cleared (you can manually do this with the Zion web app - see the following image), send a command to the Braccio to move an object from one place (step 3) back to the position where the object was before.

![image](https://github.com/user-attachments/assets/c56eae5c-17ce-4cee-98da-91699beca911)


https://github.com/user-attachments/assets/70bcdca4-ee73-4eab-bd80-5039a33f4a1e

**Advance:**

You have both our Tiltmeter and Ultrasonic Distance Level sensors.

Now, you need to move the Braccio if one of the sensors triggers an alarm.

For example:

* If neither the Tiltmeter nor the Ultrasonic Distance Level sensor has an alarm, do not move the Braccio.
* If either the Tiltmeter or the Ultrasonic Distance Level sensor triggers an alarm, move the Braccio.
* If both the Tiltmeter and the Ultrasonic Distance Level sensors have alarms, do not move the Braccio.
