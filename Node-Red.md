## Guides
* [Node Red Tutorials](http://noderedguide.com/node-red-lecture-2-building-your-first-flows-15/)
* Useful Guide available  [here](http://www.steves-internet-guide.com/node-red-overview/)
* Lighting Guide [here](https://diyfuturism.com/index.php/2017/12/14/basic-node-red-flows-for-automating-lighting-with-home-assistant/)
* [List of nodes for Home Automation](https://diyfuturism.com/index.php/2017/11/26/big-list-of-home-automation-nodes-for-node-red/)

### FAQ
* Where is the node-red installation directory on the PI headless Server? :/home/ubuntu/.node-red
* Where can I find the cofor the individual nodes? : /home/ubuntu/.node-red/node_modules
* How to restart nodered:  sudo systemctl restart nodered.service
 

## Displaying Static Content
* Add a location for static content to your settings file (settings.js) in ~/./node-red/ For example

```json
httpStatic: '/home/ubuntu/.node-red/static',
```



An image called test.jpg placed in the static directory can then be displayed with

```html
<img src="/test.jpg">

```
## Using HTTP Request

* [See this tutorial](https://stevesnoderedguide.com/node-red-http-request-node-beginners)
* [JSON Test Site](https://jsonplaceholder.typicode.com/)

![HTTP Request with JSON body](https://github.com/johnosbb/arduino_automation/blob/master/REquestNode.png)


## Integrating with Dropbox


### Configuration node

![DropboxB DataConfiguration](https://github.com/johnosbb/arduino_automation/blob/master/DropBoxConfig.png)


Request an access token on https://www.dropbox.com/developers/apps/info/

Make sure you set the required permissions before generating the access token otherwise you will get an error like: 

```json
 {"error_summary": "missing_scope/.", "error": {".tag": "missing_scope", "required_scope": "files.content.read"}}
```

![Dropbox Setting Permissions](https://github.com/johnosbb/arduino_automation/blob/master/DropBoxConfigDevelopers.png)

[Token Expiry](https://dropbox.tech/developers/migrating-app-permissions-and-access-tokens)

### Sending a file to Dropbox

![Dropbox Setting Permissions](https://github.com/johnosbb/arduino_automation/blob/master/DropBoxSendFile.png)



## Integrating with MongoDB

Based on the use of node-red-node-mongodb

Setting up the database configuration

![MongoDB DataConfiguration](https://github.com/johnosbb/arduino_automation/blob/master/MongoDBNodeRedConfiguration.png)

Configuring an in node to retrieve some data

![MongoDB Configuration](https://github.com/johnosbb/arduino_automation/blob/master/MongoDBNodeRedConfiguration2.png)

Configuring an out node to insert some data

![HTTP Request with JSON body](https://github.com/johnosbb/arduino_automation/blob/master/MongoDBNodeRedConfiguration3.png)



![HTTP Request with JSON body](https://github.com/johnosbb/arduino_automation/blob/master/MongoDBNodeRedConfiguration4.png)

[Storing images on MongoDB](https://github.com/sk-Jahangeer/media-upload-node-mongo/blob/master/index.js)

## Parsing Messages
Given a message like:
``` json
tele/SENSORS_FRONT/STATE : msg : Object
object
topic: "tele/SENSORS_FRONT/STATE"
payload: object
Time: "2021-09-16T18:51:08"
Uptime: "0T10:19:09"
UptimeSec: 37149
Heap: 27
SleepMode: "Dynamic"
Sleep: 50
LoadAvg: 19
MqttCount: 1
POWER1: "OFF"
POWER2: "OFF"
Wifi: object
qos: 0
retain: false
_msgid: "b8c0580330e8a880"


```
We can parse it with a switch node as follows

![Switch Node](https://github.com/johnosbb/arduino_automation/blob/master/SwitchNode.jpg)

Or a Function Node:

``` javascript
msg.payload=msg.payload.POWER1;
node.warn(msg.payload);
return msg;
```

Run this script to update rasbian or hassbian image:
> bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)  
node-red-start  
Then point your browser to localhost:1880  
To start nodered as a service use: sudo systemctl enable nodered.service  
Integrating with HomeAssistant  

Open nodered in a browser  
Got to the menu selector on the top right  
select mange pallette  
select the install tab  
select and install the 'node-red-contrib-home-assistant' package  
Restart nodered service with - sudo systemctl restart nodered.service  
See Here (HASS & Node-Red - Integrating Them Together)  

## Dash Board
Url 192.168.1.xxx:1880/ui 




## Embedding an Image into a Node Red DashBoard
* https://discourse.nodered.org/t/getting-image-in-dashboard/228/15

# Using Template Nodes
* [Template Nodes](http://noderedguide.com/tutorial-node-red-dashboards-creating-your-own-ui-widget/)

# Starting on Boot
* https://nodered.org/docs/faq/starting-node-red-on-boot: [Here](https://nodered.org/docs/faq/starting-node-red-on-boot)

# Node Red as a Service on PI
* [See here](https://www.aaflalo.me/2014/07/node-red-init-d-script-and-systemd-unit/)
* [And here](https://gist.github.com/Belphemur/3f6d3bf211b0e8a18d93)

``` bash
# This script work on any system using systemd as the init process.
# It works on Debian/Raspbian Jessie.
# If you have Debian/Rapbian Wheezy and want to use this script with systemd
# follow the information here : https://wiki.debian.org/systemd

# To easily download, install and set at startup:
# wget -O /tmp/download https://gist.github.com/Belphemur/3f6d3bf211b0e8a18d93/download && sudo tar -zxf /tmp/download --strip-components 1 -C /etc/systemd/system/ && sudo systemctl --reload-daemon && sudo systemctl enable Node-RED

# To consult the log : journalctl -u Node-RED
[Unit]
Description=Node-RED is a tool for wiring together hardware devices, APIs and online services in new and interesting ways.
After=syslog.target network.target
Documentation=http://nodered.org/

[Service]
Environment="NODE_OPTIONS=--max-old-space-size=128"
Environment="NODE_RED_OPTIONS=-v"
#Full Path to Node.js
ExecStart=/usr/local/bin/node-red-pi --max-old-space-size=256  $NODE_OPTIONS red.js $NODE_RED_OPTIONS
WorkingDirectory=/home/ubuntu/node-red/
# User/Group that launches node-RED (it's advised to create a new user for Node-RED)
# You can do : sudo useradd node-red
# then change the User=root by User=node-red
User=ubuntu
Group=ubuntu
Nice=10
SyslogIdentifier=Node-RED
StandardOutput=syslog
# Make Node-RED restart if it fails
Restart=on-failure
# Node-RED need a SIGINT to be notified to stop
KillSignal=SIGINT

[Install]
WantedBy=multi-user.target
```
* In /etc/systemd/system create a sym link
*  sudo ln -s /lib/systemd/system/nodered.service nodered.service
*  sudo systemctl enable Node-Red.service
*  sudo systemctl start Node-Red.service
*  journalctl -u nodered.service -b (Shows Node Red logs when running as a service)



# Custom Nodes
* [Debugging Custom Nodes](https://discourse.nodered.org/t/how-to-proper-debug-custom-node/9308/13)


# Interfacing with RestDB.io
## Getting Data 

![Switch Node](https://github.com/johnosbb/Automation/blob/master/restdbio.png)

Details for the function node

``` javascript
var apikey = "7a................................";
msg.method = "GET";
msg.headers = { "x-apikey" : apikey };
msg.url = "https://xxxxxx-xxx.restdb.io/rest/Events";
return msg;
````

## Adding New Data
![Switch Node](https://github.com/johnosbb/Automation/blob/master/restdbioPost.png)

Details for the function node

``` javascript
var apikey = "7a3.....................................e";
var date = new Date();
var data = { "date" : date, "type" : "motion", "details" : "Test Sensor Activated"};
msg.method = "POST";
msg.headers = { "x-apikey" : apikey , 'content-type': 'application/json' };
msg.url = "https://xxxxxx-xxxx.restdb.io/rest/events";
msg.payload = JSON.stringify(data);
return msg;
````