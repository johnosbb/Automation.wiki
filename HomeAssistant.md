Controlling SonOff devices from HomeAssistant

[SonOff HomeAssistant Control](https://github.com/misperry/SonOff_HASS_MQTT)


Installing components in Hassbian (not HASIO)
* sudo apt update && sudo apt upgrade
* sudo hassbian-config upgrade hassbian-script
---------------------------------------
* Installing mosquitto in Hassbian
* sudo hassbian-config install mosquitto

-----------------------------------------------
* Installing Samba in Hassbian
* sudo hassbian-config install samba

-----------------------------------------
Node Red ([Install Guide](http://bitluni.net/how-to-node-red/))
* Run this script to update rasbian or hassbian image:  bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)
*  node-red-start
*  Then point your browser to localhost:1880 
*  To start nodered as a service use: sudo systemctl enable nodered.service
