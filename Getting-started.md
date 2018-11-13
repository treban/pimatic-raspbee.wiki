Welcome to the pimatic-raspbee wiki!

-----------------------
#### The first step is to install the Deconz software on the device on which the Zigbee module is installed.
* run the software as package installation -> [deconz installation guide](https://github.com/treban/pimatic-raspbee/wiki/Installation-of-deCONZ)
* run deconz as docker container -> [marthoc github project](https://github.com/marthoc/docker-deconz#deconz-docker-image)
-----------------------
#### These are the steps for a firmware update of the hardware. 
I recommend to do a firmware update at this point directly. 
In my experience, the manual update is the most reliable. 
* update the firmware from the raspbee/conbee -> [deconz-rest-plugin wiki](https://github.com/dresden-elektronik/deconz-rest-plugin/wiki/Update-deCONZ-manually)
-----------------------
#### Pairing Devices
The deconz software is first of all independent, which means that devices must first be paired via the WebGui. You can also create groups and scenes. 
Only then a discovery performed via the pimatic plugin makes sense.

-----------------------
#### Connecting the plugin to deconz
* [pimatic-raspbee guide](https://github.com/treban/pimatic-raspbee/wiki/Connect-the-raspbee-plugin-to-deconz)