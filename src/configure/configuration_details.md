# Configuration details

## Sampling rate

Settings to use different sampling rates depending on day/night status. Sunrise/sunset is calculated based on the current time and the current device location.

- Sample on daytime: if ticked, the device samples on day time.  
  *Default: true.*
- Daytime sampling period: seconds between two consecutive sampling loops at day.  
  *Default: 1800.*

> ℹ️ **Info**
>
> The sensor will send all the available measurements on the first wake up after sunrise and sunset.

## Device location

Fixed device location coordinates which will be added to the payload.

- Latitude: device's latitude, used to calculate sunrise/sunset.  
  *Default: 42.23282.*
- Longitude: device's longitude, used to calculate sunrise/sunset.  
  *Default: -8.72264.*

## Light sensor calibration

Parameters to calculate the calibrated light value for each channel (visible and infrared). These values are obtained by laboratories such as the [IAC](https://www.iac.es/). The result will be part of the payload according to the following formula:

```rust
let magnitude_instrumental_visible = -2.5 * f32::log10(ch_visible_raw as f32 - ch_infrared_raw as f32);
let lux_visible = magnitude_instrumental_visible * calibration_slope_visible + calibration_offset_visible;

# Magnitude of the infrarred channel is also calculated but at this moment it's not used by scientists
let magnitude_instrumental_infrared = -2.5 * f32::log10(ch_infrared_raw as f32);
let lux_infrared = magnitude_instrumental_infrared * calibration_slope_infrared + calibration_offset_infrared;
```
- Calibration offset.  
  *Default: 0.0.*
- Calibration slope.  
  *Default: 1.0.*

> ℹ️ **Info**
>
> During daylight, this sensor may return overflow values. The user can choose to reduce the sensor's gain during daytime to avoid this.

## External WiFi

Credentials used to connect to user's WiFi and send the data to the Internet.
- SSID
- Password

## Captive WiFi

Credentials used to connect to configuration's WiFi AP.
- SSID.  
  *Default: dark_sky.*
- Password.  
  *Default: dark_sky.*

## MQTT (available for WiFi and cellular version)

Credentials to connect to the MQTT broker.
- Server: broker URL.
- Port: broker port.
- User (empty for *no user*)
- Password (empty for *no password*)
- The MQTT topic prefix used by the device to send the measurements. The topic's format is `{mqtt_measurements_topic_prefix}/{device_wifi_mac}`.  
  *Default: "dark-sky/up".*
- The MQTT topic prefix used by the device to send the diagnostics. The topic's format is `{mqtt_diagnostics_topic_prefix}/{device_wifi_mac}`.  
  *Default: "dark-sky/diag".*

## Modem (available for cellular version)

Credentials to use the SIM card.
- APN
- User (empty for *no user*).
- Password (empty for *no password*).
- Region.  
  *Default: Europe.*
- Radio access technology.  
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
- DevEUI: 16 bits representing a hex number.  
  *Default: MAC address (ID) + FFFF at the end.*
- AppEUI aka. JoinEUI: 16 bits representing a hex number.  
  *Default: 0000000000000000.*
- AppKey: 32 bits representing a hex number.
- The frame port (fport) used by the device to send the measurements.  
  *Default: 2.*
- The frame port (fport) used by the device to send the diagnostics.  
  *Default: 3.*

## Connectivity options

### WiFi and Cellular

Both connectivity options send data through an MQTT broker. The payloads and the diagnostics messages are sent to different topics that can be configured in the user settings.

The output payload is a JSON-formatted string containing the statistics of all the sensors as well as some extra parameters such as battery, timestamp and coordinates. For example:

```json
{
  "ts": 1696934921,  // Unix timestamp
  "bat": 4.167187,   // Battery voltage
  "accel": [         // Acceleration
    -0.0012748645,      // X axis
    -0.2587975,         // Y axis
    -10.163221          // Z axis
  ],
  "lux": [           // Light
    55544.266,           // Channel 1 (visible)
    42629.668,           // Channel 2 (infrared)
    -11.861529           // Calibrated value (visible)
    -11.574208           // Calibrated value (infrared)
  ],
  "amb": [           // Ambient parameters
    25.810051,           // Temperature
    68.154015,           // Relative humidity
    100974.91            // Pressure
  ],
  "accel_sd": [      // Acceleration (Standard deviation)
    0.00698272,
    0.025965577,
    0.026446905
  ],
  "lux_sd": [        // Light (Standard deviation)
    722.5713,
    565.53827,
    0.014144407,
    0.014425586
  ],
  "amb_sd": [        // Ambient parameters (Standard deviation)
    0.59440166,
    0.8472905,
    5311.8823
  ],
  "loc": [
    42.23282,   // Latitude
    -8.72264    // Longitude
  ],
  "loc_sd": [
    0.014144407, // Latitude (Standard deviation)
    0.014425586  // Longitude (Standard deviation)
  ],
  "loc_tries": [
    10,         // Total location requests
    8           // Locations acquired
  ],
}
```

Similarly to the payload, the diagnostics message is a JSON-formatted string:

```json
{
  "ts": 1722507023,   // Unix timestamp
  "signal": 13,       // Approximate signal level (percentage)
  "uptimes": 0,       // Sampling (wake-up) cycles without reset
  "secs_until_comms": 5,
  "secs_until_gnss": 0,
  "reset": 6          // MCU Reset reason (see https://docs.esp-rs.org/esp-idf-hal/esp_idf_hal/reset/enum.ResetReason.html)
}
```

### LoRaWAN

The payloads and the diagnostics messages are sent to different frame ports (fports) that can be configured in the user settings. The packets are equivalent to the ones shown in [WiFi and Cellular](#wifi-and-cellular) but [CBOR-encoded](https://cbor.io/).

Since CBOR is a binary format, many LoRaWAN network servers (The Things Network, ChirpStack and so on) may encode the data as base64. To decode it use something similar to this Python snippet:

```python
import base64
import json
import cbor2


def decode_payload(payload: str) -> str:
    payload_cbor: bytes = base64.b64decode(payload)
    payload_dict: dict = cbor2.loads(payload_cbor)
    payload_str = json.dumps(payload_dict)

    return payload_str
```
