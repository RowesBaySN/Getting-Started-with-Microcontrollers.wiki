## Materials Required:  
•	1 x Duinotech Wi-Fi Mini ESP8266 Main Board ----------------- (Can be sourced from ```Jaycar Electronics```)  
•	1 x BMP180 Module ------------------------------------------- (Can be sourced from ```Core Electronics```)  
•	1 x Solderless Breadboard ----------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	5 x Jumper/Dupont Cables ------------------------------------ (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x Micro USB Cable ----------------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
  
  
```Why do we want to monitor Barometric Pressure?``` So:  
  
You can feel how your ecosystem feels, and  
• observe relationships between exposed areas and pressure  
• predict weather from air compressions  
• understand ecosystem health  
• assess air quality  
  
  
## ThingSpeak
Navigate to the ThingSpeak website and sign-in.  
When signed in, click on the ```New Channel``` button.
Fill in the Name field with a channel name, then add a Description if you'd like.  
Set Field 1 to 'Temperature (C)'.  
Set Field 2 to 'Altitude (M)'.  
Set Field 3 to 'Pressure in Deployment Area (Pa)'.  
Set Field 4 to 'Pressure at Sea Level (Pa)'.  
You’ll need to make a copy/note of your Channel Number and Write API Key. To do this, navigate to the ```API Keys``` tab, and note the ```Write API Key```.  
  
  
## Wiring  
Connect your BMP180 and WiFi Mini to your Breadboard.  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/5444d0a4-4009-4d4f-9887-f6749753c347" width="220"/> 
  
Connect a jumper cable in row with the + on the BMP180 to 5V on the WiFi Mini,  
Connect a jumper cable in row with the - on the BMP180 to GND on the WiFi Mini,  
Connect a jumper cable in row with the CL on the BMP180 to D1 on the WiFi Mini,  
Connect a jumper cable in row with the DA on the BMP180 to D2 on the WiFi Mini,  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/04fc11ab-21e5-4d95-af2c-307513b52907" height="210"/> 
 <img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/2ff47aae-fb90-434b-bf90-e9a68acd4d78" height="210"/> 
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/2f5a4dee-c7d5-49ea-9890-e622191aed79" height="210"/> 
 <img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/ef348de7-f4fe-4e36-8f60-90ab3819872f" height="210"/> 
    
Connect a cable from the D0 pin to RST pin on the WiFi Mini board for the deep sleep function.  
```When uploading code disconnect the jumper cable to the RST pin!```  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/04fc11ab-21e5-4d95-af2c-307513b52907" height="610"/> 
  
## Installing the BMP180 Library  
In order to use the BMP180 sensor, the library for it must be installed through the library manager, which can be accessed by going to:  
```Sketch --> Include Library --> Manage Libraries…```  
Enter “BMP180” in the search field and look through the list for “BMP085 Library by Adafruit”. Click the “Install” button, or “Update” from an earlier version.  
  
  
## Understanding the Base Code  
The code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/BMP180_Base/BMP180_Base.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  
  
Once all of that has been completed click the upload button and wait for it to finish, then open the serial monitor (it’s a tiny magnifying glass in the top-right) and see the values flowing through.  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/693fa528-bbc9-4864-a445-8b87cc0b746f" width="500"/> 
  
The BMP180 device uses a communication protocol called I2C. This means we use the SCL and SDA pins of your Arduino. The libraries used also do a lot of math for us so we can optimize our code to look more readable and clean! We get the values from the sensor by calling the following functions:  
  
•	```readTemperature()``` function returns the temperature from the sensor.  
•	```readPressure()``` function returns the barometric pressure from the sensor.  
•	```readAltitude(seaLevelPressure_hPa * 100)``` function calculates the altitude (in meters) from the specified atmospheric pressure (in hPa).  
•	```readSealevelPressure()``` function calculates the sea-level pressure (in hPa).  
  
  
## Uploading ThingSpeak Code  
The ThingSpeak code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/Soil_Moisture_ThingSpeak/Soil_Moisture_ThingSpeak.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  

Parameters you need to change:  
1.	Change the DRY value on line 19 to your written dry value  
2.	Change the WET value on line 20 to your written wet value  
3.	SSID: Put your Wi-FI connections name inside the “” on line 23  
4.	Password: Put your Wi-Fi connections password inside the “” on line 24  
5.	Enter your ThingSpeak channels number before the ; on line 29  
6.	Put your ThingSpeak Write API Key in the “” on line 30  
  
Once all of that has been completed click the ```upload``` button and wait for it to finish, your data should now be transmitting to ThingSpeak.  
  
Insert the probe into a plant or soil of your choice to start recording and visualising data! (Note that it is not a waterproof design as of this instance so keep the other components away from moisture.)  
  
If you would like your data to be accessible by others, ensure that your ThingSpeak channel is set to Public, which can be done by going to the Sharing tab and setting it to ‘Share channel with everyone’.   