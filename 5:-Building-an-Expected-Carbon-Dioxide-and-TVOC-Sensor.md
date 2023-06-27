## Materials Required:  
•	1 x Duinotech Wi-Fi Mini ESP8266 Main Board ----------------- (Can be sourced from ```Jaycar Electronics```)  
•	1 x SGP-30 -------------------------------------------------- (Can be sourced from ```Core Electronics```)  
•	1 x Solderless Breadboard ----------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	4 x Jumper/Dupont Cables ------------------------------------ (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x Micro USB Cable ----------------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
  
  
```Why do we want C02 and TVOC sensors?``` To:  
  
You can feel how your plants / soils feel, and  
•	Feel how our city feels  
•	Understand the flows and relationships of data leading to pollution  
•	Identify strategies to minimise exposure and live healthier  
  
  
## ThingSpeak
Navigate to the ThingSpeak website and sign-in.  
When signed in, click on the ```New Channel``` button.
Fill in the Name field with a channel name, then add a Description if you'd like.  
Set Field 1 to 'Expected Carbon Dioxide' and set Field 2 to 'TVOC'.  
You’ll need to make a copy/note of your Channel Number and Write API Key. To do this, navigate to the ```API Keys``` tab, and note the ```Write API Key```.  
  
  
## Wiring  
Connect 4 Jumper Cables to pins aligned with the SGP-30.  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/d289c3c2-571c-4abe-989b-75c5879b8652" width="240"/> 
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/86390dc7-8552-41f4-9ccd-2c3a8c2ef345" width="240"/> 
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/d75d41b1-84d4-4464-9886-a396da93b9e5" width="240"/> 
  
Connect the jumper cable in line with the VIN pin on the SGP-30 to 5V on the WiFi Mini,  
Connect the jumper cable in line with the GND pin on the SGP-30 to GND on the WiFi Mini,  
Connect the jumper cable in line with the SCL pin on the SGP-30 to D1 on the WiFi Mini,  
Connect the jumper cable in line with the SDA pin on the SGP-30 to D2 on the WiFi Mini,  
Connect a cable from the D0 pin to RST pin on the WiFi Mini board for the deep sleep function.  
```When uploading code disconnect the jumper cable to the RST pin!```  
  
  
## Installing the SGP-30 Library  
In order to use the SGP-30 sensor, the library for it must be installed through the library manager, which can be accessed by going to:  
```Sketch --> Include Library --> Manage Libraries…```  
Enter “SGP30” in the search field and look through the list for “Adafruit SGP30 Sensor”. Click the “Install” button, or “Update” from an earlier version.   you will also need to install the Adafruit_Sensor library, which is also available in the Arduino Library Manager, if you haven't already.  
  
  
## Base code for SGP-30  
The code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/SGP-30_Base/SGP-30_Base.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  
  
Once all of that has been completed click the upload button and wait for it to finish, then open the serial monitor (it’s a tiny magnifying glass in the top-right) and see the values flowing through. Get a glass of water ready for the next part.  
  
Write down the reading when the sensor prongs are dry. Then submerse your sensor probe around halfway into the glass of water and wait for the readings to stabilize before noting down the value when wet.  
```Do not completely submerse the sensor in the water as it can damage the components.```  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/2cbf69d1-925c-403b-8afd-dfaca9f0479d" width="210"/> 
 <img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/7143363b-e078-4d31-882a-f955d3004bf2" width="210"/> 
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/addda55f-ee72-473b-93a3-0702858f2b27" width="210"/> 
 <img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/1f90bef9-81ac-445b-808a-51ed92148d22" width="210"/> 
  
  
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