## Materials Required:  
•	1 x Duinotech Wi-Fi Mini ESP8266 Main Board ----------------- (Can be sourced from Jaycar Electronics)  
•	1 x DHT11 Temperature Sensor -------------------------------- (Can be sourced from Jaycar Electronics / Core Electronics)  
•	1 x Solderless Breadboard ----------------------------------- (Can be sourced from Jaycar Electronics / Core Electronics)  
•	4 x Jumper/Dupont Cables ------------------------------------ (Can be sourced from Jaycar Electronics / Core Electronics)  
•	1 x Micro USB Cable ----------------------------------------- (Can be sourced from Jaycar Electronics / Core Electronics)  
  
  
```Why do we want to monitor temperature?``` To:  
  
•	Feel how your building feels.  
•	Optimise energy consumption and costs.  
•	See how a white roof can change how your house feels.  
  
  
## ThingSpeak
Navigate to the ThingSpeak website and sign-in.  
When signed in, click on the ```New Channel``` button.
Fill in the Name field with a channel name, then add a Description if you'd like.  
Set Field 1 to ‘Temperature’ and to enable Field 2 click the check box next to it, then add ‘Humidity’ into the text field.  
You’ll need to make a copy/note of your Channel Number and Write API Key. To do this, navigate to the ```API Keys``` tab, and note the ```Write API Key```.  
  
  
## Wiring  

Connect the first pin of the Sensor to the D3 pin on the WeMos board,  
Connect the middle pin of the Sensor to the 5V port on the WeMos board,  
Connect the third pin on the Sensor to the GND pin on the WeMos board.  
Connect a cable from the D0 pin to RST pin on the WeMos board for the deep sleep function.  

