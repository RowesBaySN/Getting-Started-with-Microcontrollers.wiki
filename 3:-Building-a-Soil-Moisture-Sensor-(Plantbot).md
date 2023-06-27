## Materials Required:  
•	1 x Duinotech Wi-Fi Mini ESP8266 Main Board ----------------- (Can be sourced from ```Jaycar Electronics```)  
•	1 x Capacitive Soil Moisture Sensor- Corrosion Resistant ---- (Can be sourced from ```Core Electronics```)  
•	1 x Solderless Breadboard ----------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	4 x Jumper/Dupont Cables ------------------------------------ (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
•	1 x Micro USB Cable ----------------------------------------- (Can be sourced from ```Jaycar Electronics / Core Electronics```)  
  
  
```Why do we want to monitor Soil Moisture?``` To:  
  
You can feel how your plants / soils feel, and  
• optimise growth conditions for ecosystems  
• optimise water usage  
• monitor sediment and erosion  
  
  
## ThingSpeak
Navigate to the ThingSpeak website and sign-in.  
When signed in, click on the ```New Channel``` button.
Fill in the Name field with a channel name, then add a Description if you'd like.  
Set Field 1 to ‘Soil Moisture Percentage (%).  
You’ll need to make a copy/note of your Channel Number and Write API Key. To do this, navigate to the ```API Keys``` tab, and note the ```Write API Key```.  
  
  
## Wiring  
Connect 3 Jumper Cables to the Soil Moisture Sensor.  
<img src="https://github.com/RowesBaySN/Getting-Started-with-Microcontrollers/assets/42950803/c41805e9-9b5c-45d4-8bfb-316dbf0ba829" width="400"/>

Connect the jumper cable connected to the blue cable of the sensor to A0 on the WiFi Mini,  
Connect the jumper cable connected to the red cable of the sensor to 5V on the WiFi Mini,  
Connect the jumper cable connected to the black cable of the sensor to GND on the WiFi Mini,  
Connect a cable from the D0 pin to RST pin on the WeMos board for the deep sleep function.  
  
  
## Uploading Code  
The code can be found [here!](https://github.com/RowesBaySN/D1Mini-DHT22-Thingspeak)  
Once you have navigated to the GitHub Repository, select the ```<> Code``` button and then ```Download ZIP```  
Once the file has downloaded, unzip it and open the .ino file.  
The Arduino IDE should automatically open displaying the code.  
  
Connect your WeMos board to the Laptop/PC with a Micro-USB Cable  
You will need to select the board and tell the software which port the board is using.  
To do this navigate to ```Tools --> Board --> *LOLIN(WEMOS)D1 Mini``` *It should be named LOLIN(WEMOS)D1 Mini, if not find a board with a similar name  
To select the port navigate to ```Tools --> Port --> *Select the COM value that shows up```  
  
  
Parameters you need to change:  
Digital Pin: Change the D value in line 13 to the appropriate Digital Pin (e.g. D3)  
SSID: Put your Wi-FI connections name inside the “” on line 19  
Password: Put your Wi-Fi connections password inside the “” on line 20  
Channel Number: Enter your ThingSpeak channels number before the ; on line 25  
API Key: Put your ThingSpeak Write API Key in the “” on line 26  
  
  
Once all of that has been completed click the ```upload``` button and wait for it to finish, your data should now be transmitting to ThingSpeak.  