This Wiki-space will incrementally include more and more information about the CO2Monitor.

## 1. Driver Installation
Drivers are required to connect the CO2Monitor to your computer and either manage it via Serial Port or upgrade its firmware. The device drivers that you may need to install if you do not have them yet are for the USB2Serial chipset CH340G. This is a very popular chipset that can be found in almost any device with usb communication coming from China.
You can download the drivers for:
* Windows - [https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/files/CH341SER.zip](https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/files/CH341SER.zip)
* Mac - [https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/files/CH341SER.zip](https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/files/CH341SER.zip)

## 2. Find COM Port
To find out on which COM Port the device has installed, open Device manager and browse to "Ports".

![](https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/wiki/devmgr.PNG)

Note: If you change the USB port, also the COM Port will change

## 3. Firmware upgrade
During Firmware upgrade, your previous settings and calibration are not overwritten
To upload a new firmware:

1. Download the XLoader tool from here https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/files/XLoader.zip
2. Download the latest firmware from here: https://github.com/vlast3k/simple-co2-monitor-fw/tree/master/fw
3. Configure the tool like this:

![](https://github.com/vlast3k/simple-co2-monitor-fw/blob/master/wiki/XLoader.PNG)

4. Press upload, and in ~15 seconds the new firmware is flashed

## 4. Configuration
