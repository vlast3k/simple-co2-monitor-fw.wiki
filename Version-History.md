##### Firmware upgrade
During Firmware upgrade, your previous settings and calibration are not overwritten
To upload a new firmware:

1. Download the XLoader tool from here https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/files/XLoader.zip
2. Download the latest firmware from here: https://github.com/vlast3k/simple-co2-monitor-fw/tree/master/fw, and unzip it
3. Configure the tool like this (by adding the correct port):

![](https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/wiki/XLoader.PNG)


***
##### Configuration Utility 3.3
- Added support for OTA updates

##### Wifi FW Version 1.4.1
- Fixed an issue when making generic HTTP request - the Accept-Encoding header was send by default and was wrong, which confused some servers like IIS
- Updated to newer Wifi SDK Version (1.5.1) - for better compatibility with routers and servers

##### Wifi FW Version 1.4
- Added support to send HTTP request to a generic (e.g.) Local HTTP Server

##### CO2 FW Version 1.8.1
- Fixed an issue, that in total darkness the LEDs went off

##### Version 1.8
- Added option to adjust LED Brightness, as in some cases it was too dim. 

##### Version 1.7
CO2 Measurement
- **__Fixed a bit the formulas, without a re-calibration the device may show up to 20% higher values (more ppm)__**
- added option for resetting CO2 calibration
- added to set CO2 to a specific value and adjust calibration

Wifi
- added option to adjust data sending interval (default 2 min)
- added option to set custom URL for sending of data 

##### Version 1.4.0
* Support for http://ubidots.com. use ubik <shortKey-generated-from-profile> and ubiv <variableId>, without the < > to configure. Use the manual from here http://ubidots.com/docs/devices/ESP8266-arduino.html, remember to use the short Keys generated from the profile, as for the long - the Microcontroller may get out of memory.
* In some cases publishing to Thingspeak, did not succeed from the first time. So now added 6x retries
* In some cases WiFi module detection failed, which more or less bricked WiFi functionality. Now it works
 
##### Version 1.3.0
* Released Chrome Browser application - to allow configuring the device for Win / Mac / Linux via one and the same util. It can be downloaded from here [vAir - CO2 Monitor - Configuration Utility](https://chrome.google.com/webstore/detail/vair-co2-monitor-configur/kiangganloipimjbgolfijhaknkifhcn)
* Full redesign of menu system to simplify configuration via the Chrome App. Most important commands + examples
 * wifi "ssid","pass"
 * tskey 67FFEEDCCCC
 * lt 700 1000 1300 1600 1900 
 * reset
 * debug
 * sim 
* Enabled debugging info for Network communication - it will display more info on troubles to connect to Wifi and Thingspeak. In the next versions it will be configurable

##### Version 1.2.2
###### Display
+ Low Light - Display will show only minimal info

###### All
+ Improved startup time, especially for non-Wifi devices