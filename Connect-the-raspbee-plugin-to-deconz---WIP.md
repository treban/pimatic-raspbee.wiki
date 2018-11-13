#### Step 1: Configure the plugin
Activate the plugin and set the IP address and the port where your Deconz software can be reached. 
If the Deconz is on the same hardware as pimatic, you can use 127.0.0.1.
The default port is 80, but as described in the [deconz installation guide](https://github.com/treban/pimatic-raspbee/wiki/Installation-of-deCONZ#change-default-config), a custom port can also be used.
```
{
  "plugin": "raspbee",
  "debug": true,
  "active": true,
  "ip": "<deconz ip>",
  "port": "<deconz port>"
}
```
#### Step 2: Unlook gateway
* Login to the WebGUI 
* Go to the gateway settings
* Switch to advanced options 
* Press the "authenticate app" button

..![Unlook gateway](https://forum.pimatic.org/assets/uploads/files/1538595573742-unbenannt-resized.png)

#### Step 3: make a device discovery over the pimatic frontend
