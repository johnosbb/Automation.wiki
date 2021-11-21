# Get a remote image

* [Camera 1: http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/101/picture](http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/101/picture)
* [Camera 2: http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/201/picture](http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/201/picture)
* [Camera 3: http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/301/picture](http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/301/picture)
* [Camera 4: http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/401/picture](http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/401/picture)
* [Camera 5: http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/501/picture](http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/501/picture)
* [Camera 6: http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/601/picture](http://192.168.1.155/ISAPI/ContentMgmt/StreamingProxy/channels/601/picture)


# Reference
* [HKVision Document](https://www.hikvision.com/content/dam/hikvision/en/support/download/how-to/ipc/How%20to%20Get%20IPC%20MJPEG%20Stream%20via%20HTTP%20Commands.pdf)
* [HKVision Reference](https://www.hikvision.com/content/dam/hikvision/en/support/how-to/how-to-document/nvr/How-to-Add-IP-Camera-with-Custom-Protocol.pdf)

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
