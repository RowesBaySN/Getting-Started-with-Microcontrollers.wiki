## Materials Required:  
•	1 x Duinotech Wi-Fi Mini ESP8266 Main Board ----------------- (Can be sourced from ```Jaycar Electronics```)  
•	1 x Capacitive Soil Moisture Sensor- Corrosion Resistant ---- (Can be sourced from ```Core Electronics```)  
•	1 x Solderless Breadboard ----------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	4 x Jumper/Dupont Cables ------------------------------------ (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x Micro USB Cable ----------------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
  
  
```Why do we want to monitor Soil Moisture?``` So:  
  
You can feel how your plants / soils feel, and  
• optimise growth conditions for ecosystems  
• optimise water usage  
• monitor sediment and erosion  
  
  
## Review  
A soil moisture sensor is practically a big resistor. The more conductive fluid (water) that is applied across the connection (between the arrows) creates less resistance, allowing for more voltage to flow through to the microcontroller (WiFi Mini), which can be manipulated to depict the conditions as more moist!  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/eca86046-f92c-4826-b878-8133bd91d659" width="600"/>  
  
  
## ThingSpeak
Navigate to the ThingSpeak website and sign-in.  
When signed in, click on the ```New Channel``` button.
Fill in the Name field with a channel name, then add a Description if you'd like.  
Set Field 1 to 'Soil Moisture Percentage (%)'.  
You’ll need to make a copy/note of your Channel Number and Write API Key. To do this, navigate to the ```API Keys``` tab, and note the ```Write API Key```.  
  
  
## Wiring  
Connect 3 Jumper Cables to the Soil Moisture Sensor.  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/c41805e9-9b5c-45d4-8bfb-316dbf0ba829" width="400"/>

Connect the jumper cable connected to the blue cable of the sensor to A0 on the WiFi Mini,  
Connect the jumper cable connected to the red cable of the sensor to 5V on the WiFi Mini,  
Connect the jumper cable connected to the black cable of the sensor to GND on the WiFi Mini,  
Connect a cable from the D0 pin to RST pin on the WiFi Mini board for the deep sleep function.  
```When uploading code disconnect the jumper cable to the RST pin!```  
  
  
## Calibration of the Soil Moisture Sensor  
The code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/Soil_Moisture_Calibration/Soil_Moisture_Calibration.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
Alternatively, you can just copy and paste the code into your open Arduino IDE.  
  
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
Alternatively, you can just copy and paste the code into your open Arduino IDE.  
  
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