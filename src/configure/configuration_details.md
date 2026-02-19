# Configuration details

## Sampling rate

Settings to use different sampling rates depending on day/night status. Sunrise/sunset is calculated based on the current time and the current device location.

- **Sample on daytime**: if ticked, the device samples on day time.  
  *Default: true.*
- **Daytime sampling period**: seconds between two consecutive sampling loops at day.  
  *Default: 1800.*

> [!NOTE]
> The sensor will send all the available measurements on the first wake up after sunrise and sunset.

## Device location

> [!WARNING]
> Since **firmware version `4.0.0`** device location is only available if relevant.

Fixed device location coordinates which will be added to the payload.

- **Latitude**: device's latitude, used to calculate sunrise/sunset.  
  *Default: 42.23282.*
- **Longitude**: device's longitude, used to calculate sunrise/sunset.  
  *Default: -8.72264.*

## Light sensor calibration

> [!WARNING]
> Ligh sensor calibration is only available in **firmware version < `4.0.0`** 

Parameters to calculate the calibrated light value for each channel (visible and infrared). These values are obtained by laboratories such as the [IAC](https://www.iac.es/). The result will be part of the payload according to the following formula:

```rust
let magnitude_instrumental_visible = -2.5 * f32::log10(ch_visible_raw as f32 - ch_infrared_raw as f32);
let lux_visible = magnitude_instrumental_visible * calibration_slope_visible + calibration_offset_visible;

# Magnitude of the infrarred channel is also calculated but at this moment it's not used by scientists
let magnitude_instrumental_infrared = -2.5 * f32::log10(ch_infrared_raw as f32);
let lux_infrared = magnitude_instrumental_infrared * calibration_slope_infrared + calibration_offset_infrared;
```
- **Calibration offset**.  
  *Default: 0.0.*
- **Calibration slope**.
  *Default: 1.0.*

> [!NOTE]
> During daylight, this sensor may return overflow values. The user can choose to reduce the sensor's gain during daytime to avoid this.

## External WiFi

Credentials used to connect to user's WiFi and send the data to the Internet.
- **SSID**
- **Password**

## Captive WiFi

Credentials used to connect to configuration's WiFi AP.
- **SSID**.  
  *Default: dark_sky.*
- **Password**.  
  *Default: dark_sky.*

## MQTT (available for WiFi and cellular version)

Credentials to connect to the MQTT broker.
- **Server**: broker URL.
- **Port**: broker port.
- **User**: MQTT user.  
  *Default: no user*
- **Password**: MQTT password.  
  *Default: no password*
- **Measurements topic prefix**: the MQTT topic prefix used by the device to send the measurements. The topic's format is `{mqtt_measurements_topic_prefix}/{device_wifi_mac}`.  
  *Default: "dark-sky/up".*
- **Diagnostics topic prefix**: the MQTT topic prefix used by the device to send the diagnostics. The topic's format is `{mqtt_diagnostics_topic_prefix}/{device_wifi_mac}`.  
  *Default: "dark-sky/diag".*

### TLS/SSL

> [!WARNING]
> Available since **firmware version `4.0.0`**

- **Enable TLS/SSL**.  
  *Default: false*
- **CA Certificate** (PEM format): CA certificate to use in the communication.

## Modem (available for cellular version)

Credentials to use the SIM card.
- **APN**
- **User** (empty for *no user*).
- **Password** (empty for *no password*).
- **Region**.  
  *Default: Europe.*
- **Radio access technology**.  
  *Default: ltem.*

### Connectivity regions
|                       |        2G       |   LTE-M  |  NB-IoT  |
|:---------------------:|:---------------:|:--------:|:--------:|
| Africa                | 900MHz, 1800MHz | 3, 20    | N/A      |
| Asia                  | 900MHz, 1800MHz | 3, 8, 20 | 3, 8, 28 |
| Europe                | 900MHz, 1800MHz | 3, 8, 20 | 3, 8, 20 |
| North America         | 850MHz, 1900MHz | 2, 4, 12 | 4, 5     |
| Central/South America | 850MHz, 1900MHz | 3, 4, 28 | 28       |
| Oceania               | 900MHz, 1800MHz | 3, 28    | N/A      |
| ALL BANDS ENABLED     | *               | *        | *        |

## LoRaWAN (avaiable for LoRaWAN version)

Credentials to connect to a LoRaWAN server using OTAA activation mode.
- **DevEUI**: 16 bits representing a hex number.  
  *Default: MAC address (ID) + FFFF at the end.*
- **AppEUI** aka. JoinEUI: 16 bits representing a hex number.  
  *Default: 0000000000000000.*
- **AppKey**: 32 bits representing a hex number.
- **The frame port** (fport) used by the device to send the measurements.  
  *Default: 2.*
- **The frame port** (fport) used by the device to send the diagnostics.  
  *Default: 3.*
