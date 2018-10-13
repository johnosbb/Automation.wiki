Controlling SonOff devices from HomeAssistant

[SonOff HomeAssistant Control](https://github.com/misperry/SonOff_HASS_MQTT)

Controlling Home Assistant
* sudo systemctl stop home-assistant@homeassistant.service
* sudo systemctl start home-assistant@homeassistant.service
* sudo systemctl restart home-assistant@homeassistant.service

Installing components in Hassbian (not HASIO)
* sudo apt update && sudo apt upgrade
* sudo hassbian-config upgrade hassbian-script
---------------------------------------
* Installing mosquitto in Hassbian
* sudo hassbian-config install mosquitto
* Adding a user: sudo mosquitto_passwd -c /etc/mosquitto/pwfile yourusername


-----------------------------------------------
* Installing Samba in Hassbian
* sudo hassbian-config install samba

-----------------------------------------
Node Red ([Install Guide](http://bitluni.net/how-to-node-red/))
* Run this script to update rasbian or hassbian image:  bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)
*  node-red-start
*  Then point your browser to localhost:1880 
*  To start nodered as a service use: sudo systemctl enable nodered.service
-------------------------------------------------
Integrating with HomeAssistant
* Open nodered in a browser
* Got to the menu selector on the top right
* select mange pallette
* select the install tab
* select and install the 'node-red-contrib-home-assistant' package
* Restart nodered service with - sudo systemctl restart nodered.service
-------------------------------------------------
Setting up DuckDNS
* mkdir duckdns
* cd duckdns
* vi duck.sh
* echo url="https://www.duckdns.org/update?domains=YOURDOMAINz&token=YOURTOKEN&ip=" | curl -k -o ~/duckdns/duck.log -K -
* chmod 700 duck.sh
* crontab -e
* */5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
* ./duck.sh
* cat duck.log, confirm* it says 'OK'
* sudo service cron start

-----------------------------------------------------
Managing Systems Services
* systemctl list-units
