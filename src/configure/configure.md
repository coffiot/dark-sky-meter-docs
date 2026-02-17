# How to configure
> ℹ️ **Info**
>
> You can enter configuration mode by placing the device upside down and forcing a reset.  
> If done using this method, skip steps 1 and 2.

1. Open the enclosure by removing the 6 screws to access the board.
![dark_sky_screws.jpg](../assets/dark_sky_screws.jpg)

2. Enter configuration mode by reseting the board while USER button is pressed. This will bring up a WiFi AP and the buzzer will beep 3 times (in the first hardware revisions, there was an LED instead of a buzzer).
![dark_sky_buttons.jpg](../assets/dark_sky_buttons.jpg)

3. Connect to the WiFi AP from a laptop or a smartphone (*default user/pass are dark_sky/dark_sky*).
4. Access http://192.168.71.1.

![darksky_index_config.png](../assets/darksky_index_config.png)

5. Go to the configuration form. For specific field information, see [configuration details](./configuration_details.md).

> ℹ️ **Info**
>
> Depending on the board version, different fields may be available.

-------

### Dark Sky WiFi configuration form
![dark_sky_configuration_wifi.png](../assets/dark_sky_configuration_wifi.png)

### Dark Sky Cellular configuration form
![dark_sky_configuration_cellular.png](../assets/dark_sky_configuration_cellular.png)

### Dark Sky LoRaWAN configuration form
![dark_sky_configuration_lorawan.png](../assets/dark_sky_configuration_lorawan.png)
