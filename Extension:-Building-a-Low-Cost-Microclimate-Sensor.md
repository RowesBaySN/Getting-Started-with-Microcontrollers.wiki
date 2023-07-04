## Materials Required:  
•	1 x Duinotech Wi-Fi Mini ESP8266 Main Board ----------------- (Can be sourced from ```Jaycar Electronics```)  
•	1 x Ambient Light Sensor ------------------------------------ (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x DHT11 Temperature / Humidity Sensor --------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x Solderless Breadboard ----------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	7 x Jumper/Dupont Cables ------------------------------------ (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x Micro USB Cable ----------------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
  
  
```Why do we want Microclimate sensors?``` So:  
  
You can:  
•	Feel how your plants feel  
•	Feel how our animals feel  
•	Feel how our cities feel  
•	Feel how our buildings feel  
•	Feel how our homes feel  
•	Understand the flows and relationships of environments and data  
•	Identify strategies to help our natural wildlife live healthier  
•	Enhance urban planning and design through collecting data across different areas of a city.
•	Improve agriculture and farming practices by providing real-time information on environmental conditions.  
  
  
## ThingSpeak  
Navigate to the ThingSpeak website and sign-in.  
When signed in, click on the ```New Channel``` button.
Fill in the Name field with a channel name, then add a Description if you'd like.  
Set Field 1 to 'Temperature (*C)'.  
Set Field 2 to 'Humidity (%)'.  
Set Field 3 to 'Light (Analog)'.  
You’ll need to make a copy/note of your Channel Number and Write API Key. To do this, navigate to the ```API Keys``` tab, and note the ```Write API Key```.  
  
  
## Wiring  
Connect 3 Jumper Cables into the light sensor pins.  
Connect a jumper cable to GND on the WiFi Mini and position it along the Breadboard where it doesn't touch or interfere with any components (Should not be in the same row as 3V3!),  
Connect a jumper cable to 3V3 on the WiFi Mini and position it along the Breadboard where it doesn't touch or interfere with any components (Should not be in the same row as GND!),  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/e87ed4e3-7622-4415-9fe0-f503d0a4ce9c" width="240"/> 
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/e330dcbd-2ee9-4f84-ba8e-e86d420c0554" width="240"/> 
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/53f66e28-e0bf-412c-986d-d1dc574d9f52" width="240"/> 
  
   
Connect the jumper cable in line with the black wire on the Light Sensor to the GND row on the Breadboard,  
Connect the jumper cable in line with the red wire on the Light Sensor to the 3.3V row on the Breadboard,  
Connect the jumper cable in line with the blue wire on the Light Sensor to A0 on the WiFi Mini,  
Connect the Temperature and Humidity sensor (DHT-11) to the Breadboard,  
Connect the jumper cable in line with the S pin on the Temperature and Humidity Sensor to D3 on the WiFi Mini,  
Connect the jumper cable in line with the middle pin on the Temperature and Humidity Sensor to the 3.3V row on the Breadboard,  
Connect the jumper cable in line with the last pin on the Temperature and Humidity Sensor to the GND row on the Breadboard,  
  
Connect a cable from the D0 pin to RST pin on the WeMos board for the deep sleep function.  
```When uploading code disconnect the jumper cable to the RST pin!```  
  
  
## Base code for Light Sensor  
The code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/Light_Sensor_Base/Light_Sensor_Base.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  
  
Once all of that has been completed click the upload button and wait for it to finish, then open the serial monitor (it’s a tiny magnifying glass in the top-right) and see the values flowing through.  
  
  
## Calibration of the Light Sensor  
With low-cost ambient analog light sensors, each one has a different voltage output than the other. It's important to find this to obtain accurate values. There are a couple ways you can do this, but for now, we will be predicting the average lux indoors to generate a calibration curve. This can be done by searching your average indoor lux in your location, and then modifying the values in the code provided until you get a similar result.  
  
Adjust the voltage_min and voltage_max (Line 17 and Line 18) values to match the minimum and maximum voltage range of your sensor. Similarly, set the desired lux_min and lux_max (Line 20 and Line 21) values based on the lux range you expect to measure.  
  
The voltage_to_lux function converts the sensor voltage to lux using a linear calibration method. The analogRead function is used to read the analog value from the sensor, and then it is converted to a voltage value by scaling it using 3.3 / 1023.0, assuming the sensor operates at 3.3V.  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/a07284c8-3e12-4308-8c20-52ccd3498a78"/>  
(Above, the office space I work in on average operates in the 500-700 lux range)
  
  
## Uploading ThingSpeak Code  
The ThingSpeak code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/Light_Sensor_ThingSpeak/Light_Sensor_ThingSpeak.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  

Parameters you need to change:  
1.	Enter your previous calibration value for voltage_min before the ; on line 22  
2.	Enter your previous calibration value for voltage_max before the ; on line 23  
3.	Enter your previous calibration value for lux_min before the ; on line 25  
4.	Enter your previous calibration value for lux_max before the ; on line 26  
5.	SSID: Put your Wi-FI connections name inside the “” on line 37  
6.	Password: Put your Wi-Fi connections password inside the “” on line 38  
7.	Enter your ThingSpeak channels number before the ; on line 43  
8.	Put your ThingSpeak Write API Key in the “” on line 44  
    
Once all of that has been completed click the ```upload``` button and wait for it to finish, your data should now be transmitting to ThingSpeak.  
  
If you would like your data to be accessible by others, ensure that your ThingSpeak channel is set to Public, which can be done by going to the Sharing tab and setting it to ‘Share channel with everyone’.   