## Guides
* [Node Red Tutorials](http://noderedguide.com/node-red-lecture-2-building-your-first-flows-15/)
* Useful Guide available  [here](http://www.steves-internet-guide.com/node-red-overview/)
* Lighting Guide [here](https://diyfuturism.com/index.php/2017/12/14/basic-node-red-flows-for-automating-lighting-with-home-assistant/)
* [List of nodes for Home Automation](https://diyfuturism.com/index.php/2017/11/26/big-list-of-home-automation-nodes-for-node-red/)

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


# Interfacing with HKVision Cameras
In video Lan you can use rtsp as follows
* rtsp://192.168.1.155:554/Streaming/channels/001
## IP channel
* http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/101/picture , where 101 is the first stream of camera 1

`<div    <!DOCTYPE html>`
    `<html>`
    `<title>VLC Mozilla plugin test page</title>`
    `<body>`
    `<embed type="application/x-vlc-plugin" pluginspage="http://www.videolan.org"`
       `width="320"`
       `height="240"`
       `target="rtsp://192.168.1.155:554/Streaming/channels/001"`
       `id="vlc" />`
    `<script type="text/javascript">`
    `<!--`
    `var vlc = document.getElementById("vlc");`
`vlc.audio.toggleMute();`
`//-->`
`</script>`
`</body>`
`</html> ng-bind-html="msg.payload">`
    
`</div>`


## Embedding an Image into a Node Red DashBoard
* https://discourse.nodered.org/t/getting-image-in-dashboard/228/15

# Using Template Nodes
* [Template Nodes](http://noderedguide.com/tutorial-node-red-dashboards-creating-your-own-ui-widget/)

# Starting on Boot
* https://nodered.org/docs/faq/starting-node-red-on-boot: [Here](https://nodered.org/docs/faq/starting-node-red-on-boot)

# Node Red as a Service on PI
* [See here](https://www.aaflalo.me/2014/07/node-red-init-d-script-and-systemd-unit/)
* [And here](https://gist.github.com/Belphemur/3f6d3bf211b0e8a18d93)