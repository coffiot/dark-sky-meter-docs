# How to configure
1. Open the enclosure by removing the 6 screws to access the board.
![dark_sky_screws.jpg](./assets/dark_sky_screws.jpg)

2. Enter configuration mode by reseting the board while USER button is pressed. This will bring up a WiFi AP and the buzzer will beep 3 times (in the first hardware revisions, there was an LED instead of a buzzer).
![dark_sky_buttons.jpg](./assets/dark_sky_buttons.jpg)

3. Connect to the WiFi AP from a laptop or a smartphone (*default user/pass are dark_sky/dark_sky*).
4. Access http://192.168.71.1.

![darksky_index_config.png](./assets/darksky_index_config.png)

5. Go to the configuration form. Check the details of each field [in the project README](https://gitlab.com/scrobotics/optical-makerspace/dark-sky-meter-fw/-/blob/master/README.md?ref_type=heads).

> :information_source: **Info**
>
> Depending on the board version, different fields may be available.

![darksky_device_config.png](./assets/darksky_device_config.png)
