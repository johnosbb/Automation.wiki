# Restart the Service
sudo systemctl restart mosquitto
# Publishing from the Command Line
mosquitto_pub -u xxxxx -P xxxxx -t 'test/topic' -m 'helloWorld'
# Subscribing to all topics
 mosquitto_sub  -u xxxxx -P xxxxxx -t +/#


# Tools
MQTT.fx, java based client for Windows