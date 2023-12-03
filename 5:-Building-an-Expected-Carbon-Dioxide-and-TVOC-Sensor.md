## Materials Required:  
•	1 x Duinotech Wi-Fi Mini ESP8266 Main Board ----------------- (Can be sourced from ```Jaycar Electronics```)  
•	1 x SGP-30 -------------------------------------------------- (Can be sourced from ```Core Electronics```)  
•	1 x Solderless Breadboard ----------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	4 x Jumper/Dupont Cables ------------------------------------ (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x Micro USB Cable ----------------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
  
  
```Why do we want C02 and TVOC sensors?``` So:  
  
You can feel how your home feels, and  
•	Feel how your city feels  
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
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/1010ff9f-450a-45cd-9435-3f63816cd718" width="240"/> 
  
  
Connect the jumper cable in line with the VIN pin on the SGP-30 to 5V on the WiFi Mini,  
Connect the jumper cable in line with the GND pin on the SGP-30 to GND on the WiFi Mini,  
Connect the jumper cable in line with the SCL pin on the SGP-30 to D1 on the WiFi Mini,  
Connect the jumper cable in line with the SDA pin on the SGP-30 to D2 on the WiFi Mini.
  
  
## Installing the SGP-30 Library  
In order to use the SGP-30 sensor, the library for it must be installed through the library manager, which can be accessed by going to:  
```Sketch --> Include Library --> Manage Libraries…```  
Enter “SGP30” in the search field and look through the list for “Adafruit SGP30 Sensor”. Click the “Install” button, or “Update” from an earlier version.   you will also need to install the Adafruit_Sensor library, which is also available in the Arduino Library Manager, if you haven't already.  
  
  
## Base code for SGP-30  
The code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/SGP-30_Base/SGP-30_Base.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
Alternatively, you can just copy and paste the code into your open Arduino IDE.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  
  
Once all of that has been completed click the upload button and wait for it to finish, then open the serial monitor (it’s a tiny magnifying glass in the top-right) and see the values flowing through. (Note that the sensor takes around 12 hours to calibrate, see [here.](https://esphome.io/components/sensor/sgp30.html))  
  
  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/80ad613c-3750-4583-bb8a-1f0502254f38"/>  
  
  
## Uploading ThingSpeak Code  
The ThingSpeak code can be found [here!](https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/blob/main/Code/SGP-30_ThingSpeak/SGP-30_ThingSpeak.ino)  
Once you have navigated to the GitHub link, select the ```Download``` button, to the right of ```RAW```.  
Once the file has downloaded, open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
Alternatively, you can just copy and paste the code into your open Arduino IDE.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  

Parameters you need to change:  
1.	SSID: Put your Wi-FI connections name inside the “” on line 22  
2.	Password: Put your Wi-Fi connections password inside the “” on line 23  
3.	Enter your ThingSpeak channels number before the ; on line 28  
4.	Put your ThingSpeak Write API Key in the “” on line 29  
4.	Put your SGP-30 baseline in the () on line 65  
  
Once all of that has been completed click the ```upload``` button and wait for it to finish, your data should now be transmitting to ThingSpeak.  
  
If you would like your data to be accessible by others, ensure that your ThingSpeak channel is set to Public, which can be done by going to the Sharing tab and setting it to ‘Share channel with everyone’.   