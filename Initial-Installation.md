### Please follow these steps carefully for a successful install.
Currently, the install is a very manual process.  It is expected to be simplified in later versions.

#### Requirements
* Properly installed Arduino IDE (or other software like PlatformIO that can load, compile and flash a .ino sketch file).
* A Wemos D1 Mini or other ESP8266-based development board, such as a NodeMCU.  ESP32 boards should work, but you will need to update the libraries in the sketch file.  Honestly, an ESP32 is overkill for this project.
* A USB-to-micro USB cable

You can download the Arduino IDE for free from the [Arduino Web Site](https://www.arduino.cc/en/software).  Please see the information on that site if you need help with installation or basic use.  This document assumes you have basic knowledge of using the IDE, including adding libraries, using the board manager, etc.
#### Installation steps
1. Download the latest [release](https://github.com/Resinchem/Tailwind2MQTT/releases) from this repository.  Unzip and copy the enter \tailwind_mqtt folder to your Arduino sketch location.
2. If your install does not already have the ESP8266 board support installed, install via the Arduino --> Preferences --> Additional Board Manager.  If you need assistance with this step, see the instructions on [this page](https://arduino-esp8266.readthedocs.io/en/latest/installing.html).
3. **You must now edit the Credentials.h and Settings.h file.**  This is specific for your particular enviroment and contains info like your wifi settings, MQTT broker log in and Tailwind device IP address.  See the [Settings and Credentials](https://github.com/Resinchem/Tailwind2MQTT/wiki/Settings-and-Credentials) page for full details on each line of these files.  You can edit these files in the IDE after opening the tailwind_mqtt.ino file, or via any text editor.
4. Assure you have installed all required libraries if they are not already installed in your environment.  The bridge requires the following libraries:
* ESP8266WiFi
* ESP8266mDNS
* ESP8266WebServer
* ESP8266HTTPClient
* WiFiUdp
* ArduinoOTA
* PubSubClient
* FS.h
* ArduinoJson.h - *release v0.43 and later*

Install any missing libraries via the Library Manager

5. Connect your D1 Mini (or other board) to the computer via USB cable.  Assure you have selected the proper board and COM port via the tools menu.  Verify the sketch.

6. If no errors occur, you are ready to upload the sketch to your board.  As soon as the upload completes and the board is reset, you may wish to display the serial monitor and assure successful connection to both your WiFi and MQTT broker.  The serial monitor will also show you the IP address assigned to your bridge.

At this point, you can disconnect the bridge from the computer and move to any other location as long as the bridge can receive an adequate WiFi signal on the same 2.4GHz SSID as your Tailwind device.  You can power the bridge using a standard cell phone charger, or any other 5V DC power source.  Any future uploads to the code can be performed over-the-air (See [OTA Updates](https://github.com/Resinchem/Tailwind2MQTT/wiki/OTA-Updates) for more info).

The bridge should be fully operational.  You should be able to both send and receive MQTT messages to Tailwind, using the topics you specified in the Settings file.




