Once the files are installed open the URI of your new server in your browser of choice i.e. http://192.168.1.4

You should see an image like the one below.
![Hub-Token](https://user-images.githubusercontent.com/23568795/64640350-06f23500-d3c7-11e9-82e6-5f157e230cb8.png)

All you should need to do at this point is hit the sync button on your gateway and then reload the webpage.

If that doesn't work ensure you have made the [tcp.token file writeable](https://github.com/sktaylortrash/TCPLightingWebInterface-MQTT/wiki/Installation-for-Apache-on-Raspbian) and that the gateway ip is set in [config.inc.php](https://github.com/sktaylortrash/TCPLightingWebInterface-MQTT/wiki/ConfigurationFileCustomization)

#### You are now ready to move on to [Scheduler Configuration](https://github.com/sktaylortrash/TCPLightingWebInterface-MQTT/wiki/Setting-up-the-scheduler)