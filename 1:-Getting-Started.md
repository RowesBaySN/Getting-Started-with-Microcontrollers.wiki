# Installation and Setup

## Installing the Arduino IDE
The software can be found here: [Click me!](https://www.arduino.cc/en/Main/Software)

## Installing the appropriate libraries/boards in the Arduino IDE
WeMos D1 Mini Board  
Link: http://arduino.esp8266.com/stable/package_esp8266com_index.json  
In order to install this board you need to follow this pathway in the Arduino IDE:  
File → Preferences → Additional Board Managers URLs - insert the link above into the textbox and click ‘OK’  
Once you have done that, you’ll need to open up the Board Manager, so that it will update your board library. To do this follow the pathway in the  Arduino IDE  
Tools → Board: → Boards Manager.  
Allow this to install all necessary boards and you should now be able to utilise the suite of WeMos boards.  
You'll have to install the driver for your usb port [here.](https://www.wemos.cc/en/latest/ch340_driver.html)  
Plug in your WeMos D1 Mini and unzip the file downloaded, then navigate into the folder and run "SETUP".  
After this, select "INSTALL".


## DHT11 Libraries  
In order to use interface with the temperature sensor, two libraries will need to be installed through the library manager, which can be accessed by going to:  
```Sketch --> Include Library --> Manage Libraries…```  
Enter “dht” in the search field and look through the list for “DHT sensor library by Adafruit.” Click the “Install” button, or “Update” from an earlier version. you will also need to install the Adafruit_Sensor library, which is also available in the Arduino Library Manager.

## ThingSpeak
Sign up for ThingSpeak.  
Before we wire up everything and program it, we’ll need a platform to send data to and visualize it. Thankfully there is a low-cost solution – ThingSpeak.  
Link: [Click me!](https://thingspeak.com/ )  

This library is required for the board to communicate with and send data to ThingSpeak. To install the library, download the .zip file from: [Click me!](https://github.com/mathworks/thingspeak-arduino).  
Once that’s complete, upload the library in the IDE through this path:  
```Sketch --> Include Library --> Add .ZIP library```  
After that has been uploaded launch the Library Manager to ensure everything has been installed correctly. 
