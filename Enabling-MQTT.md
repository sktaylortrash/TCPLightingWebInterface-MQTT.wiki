### Currently this code requires an authenticated connection to the MQTT server

# config.inc.php Variables
```
$ENABLE_MQTT = 1;			// Enable MQTT State Publishing (1 = true, 0 = false)
$MQTTserver = "172.16.33.8"; 		// Change as necessary
$MQTTport = 1883;			// Change as necessary
$MQTTusername = "admin";		// Set your username
$MQTTpassword = "password";             // set your password
$MQTTsub_id = "tcp-subscriber"; 	// make sure this is unique for connecting to your server - you could use uniqid()
$MQTTpub_id = "tcp-publisher"; 		// make sure this is unique for connecting to your server - you could use uniqid()
$MQTT_prefix = "light";         	// Topic prefix for lights - ie light/<room-name>/<light-name>/<UniqueBulbID>
$ENABLE_HA_DISCO = 1;		        // Enable MQTT Publishing of Home Assistant Discovery Topics (1 = true, 0 = false)
$HASSTopic_id = "homeassistant";	// Topic prefix for Home Assistant Discovery Topics - this must match with HASS
```
## Python Script Generation
Once your lights are setup in TCP Connected bridge. You would run http://webInterfaceIP/MQTTGenerator.php  This will generate the python subscriber file mqtt_sub.py  - To run it you need the python modules - paho.mqtt.client and requests.  
### The generator only ever needs to be run again if you change the names of lights or add/remove bulbs

You can trigger the script however you like. I generally create a service for scripts like this so they always run on restart. https://tecadmin.net/setup-autorun-python-script-using-systemd/ My service definition looks like this.

```
[Unit]
Description=MQTT Sub
After=multi-user.target
Conflicts=getty@tty1.service

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/pi/mqtt_sub.py
StandardInput=tty-force

[Install]
WantedBy=multi-user.target
```

