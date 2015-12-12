While I am developing the v.Air CO2 Monitor during the nights, I am an employee of SAP daily. Since SAP is offering a great service for managing IoT devices it is clear that this is to be one of the first platforms that the device will integrate with.

For starters, there is a [great article](http://scn.sap.com/docs/DOC-63811) what explains how to get started with HCP IOT Service.

Once you have defined your deviceId, messageId, variableName and have an OAuth Access token you need to make one final step.
Open the [v.Air Monitor Configuration Tool](https://chrome.google.com/webstore/detail/vair-co2-monitor-configur/kiangganloipimjbgolfijhaknkifhcn)

And then just enter the relevant data in the configuration panel for HCP IOT and store it. This is all
 ![](https://raw.githubusercontent.com/vlast3k/simple-co2-monitor-fw/master/wiki/hcpiot_config.PNG)

Then you can follow the cool articles on the SAP SCN forums - how to create a nice HTML5 Application to display the data:

* [ESP8266 and HCP Internet Of Things Services (BETA) - Part 1](http://scn.sap.com/community/developer-center/cloud-platform/blog/2015/05/25/esp8266-and-hcp-internet-of-things-services-beta)
* [Connecting an ESP8266 to the SAP HANA Cloud Platform](http://scn.sap.com/community/cloud-platform/blog/2015/08/01/connecting-an-esp8266-to-the-sap-hana-cloud-platform)
* [RaspberryPi on SAP HCP - IoT blog series part 1: Setting-up your RaspberryPi](http://scn.sap.com/community/developer-center/cloud-platform/blog/2014/10/15/raspberrypi-on-sap-hcp-blog-series-part-1-setting-up-your-raspberrypi)
