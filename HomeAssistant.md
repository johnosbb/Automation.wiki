# HomeAssistant 2021 VM Install

## Configuring MQTT Broker

Add a new user, first turn on the advanced mode in your profile, then go to configurastion->users
![Adding a User](https://github.com/johnosbb/arduino_automation/blob/master/HAUsers.jpg)




## Adding NodeRed

Install the Addon
Configure as follows

![Node Red Config](https://github.com/johnosbb/arduino_automation/blob/master/NodeRedSetup.jpg)


## Styling LoveLace
[LoveLace](https://demo.home-assistant.io/#/lovelace/0)


# Installing in a Container
[See this guide](https://medium.com/@jordanrounds/installing-node-red-in-docker-for-home-assistant-1d56e03b4c5d)


# Controlling SonOff devices from HomeAssistant (Now Outdated)

[SonOff HomeAssistant Control](https://github.com/misperry/SonOff_HASS_MQTT)

# Controlling Home Assistant
* sudo systemctl stop home-assistant@homeassistant.service
* sudo systemctl start home-assistant@homeassistant.service
* sudo systemctl restart home-assistant@homeassistant.service

# Installing components in Hassbian (not HASIO)
* sudo apt update && sudo apt upgrade
* sudo hassbian-config upgrade hassbian-script
---------------------------------------
# Installing mosquitto in Hassbian
* sudo hassbian-config install mosquitto
* Adding a user: sudo mosquitto_passwd -c /etc/mosquitto/pwfile yourusername
* sudo systemctl stop mosquitto.service
* sudo systemctl start mosquitto.service
* sudo systemctl restart mosquitto.service
* sudo systemctl enable mosquitto.service
* sudo systemctl status mosquitto.service

Controlling under systemd
* You need to add the following to create file called /lib/systemd/system/mosquitto.service
* Add this content to it:

> > [Unit]
> > Description=Mosquitto MQTT Broker daemon
> > ConditionPathExists=/etc/mosquitto/mosquitto.conf
> > After=network.target
> > Requires=network.target

> > [Service]
> > Type=forking
> > RemainAfterExit=no
> > StartLimitInterval=0
> > PIDFile=/var/run/mosquitto.pid
> > ExecStart=/bin/sh -c "/usr/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf -d"
> > ExecReload=/bin/kill -HUP $MAINPID
> > Restart=on-failure
> > RestartSec=2

> > [Install]
> > WantedBy=multi-user.target  

Configuration directory is at  /etc/mosquitto/mosquitto.conf -d  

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
* See [Here (HASS & Node-Red - Integrating Them Together)](https://www.youtube.com/watch?v=oBbTwpezHv8&t=425s)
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


# Adding Audio services to Home Assistant
* [Using VLC](https://community.home-assistant.io/t/tts-questions/20623/4)

## Guide to Configuring Home Assistant
* [https://www.youtube.com/watch?v=EsBtyF5tZQ4&t=689s](https://www.youtube.com/watch?v=EsBtyF5tZQ4&t=689s)

Integrating with Owen Tracks
* [https://www.youtube.com/watch?v=VaWdvVVYU3A&t=307s](https://www.youtube.com/watch?v=VaWdvVVYU3A&t=307s)
