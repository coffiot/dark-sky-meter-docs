# Payload

## Diagnostics

```json
{
    "ts": 1722507023,       // Unix timestamp
    "signal": 13,           // Approximate signal level (percentage)
    "uptimes": 0,           // Sampling (wake-up) cycles without reset
    "secs_until_comms": 5,  // Seconds needed to establish the connection with the network
    "secs_until_gnss": 0,   // Seconds needed to get a fixed location
    "reset": 6              // MCU Reset reason (see https://docs.esp-rs.org/esp-idf-hal/esp_idf_hal/reset/enum.ResetReason.html)
}
```

## Data

### Version 0
> [!IMPORTANT]
> Used in firmware version < `4.0.0`


```json
{
    "ts": 1696934921,   // Unix timestamp
    "bat": 4.167187,    // Battery voltage
    "accel": [          // Acceleration
        -0.0012748645,      // X axis
        -0.2587975,         // Y axis
        -10.163221          // Z axis
    ],
    "lux": [            // Light
        55544.266,          // Channel 1 (visible)
        42629.668,          // Channel 2 (infrared)
        -11.861529          // Calibrated value (visible)
        -11.574208          // Calibrated value (infrared)
    ],
    "amb": [            // Ambient parameters
        25.810051,          // Temperature
        68.154015,          // Relative humidity
        100974.91           // Pressure
    ],
    "accel_sd": [       // Acceleration [Standard deviation]
        0.00698272,         // X axis [Standard deviation]
        0.025965577,        // Y axis [Standard deviation]
        0.026446905         // Z axis [Standard deviation]
    ],
    "lux_sd": [         // Light [Standard deviation]
        722.5713,           // Channel 1 (visible) [Standard deviation]
        565.53827,          // Channel 2 (infrared) [Standard deviation]
        0.014144407,        // Calibrated value (visible) [Standard deviation]
        0.014425586         // Calibrated value (infrared) [Standard deviation]
    ],
    "amb_sd": [         // Ambient parameters [Standard deviation]
        0.59440166,         // Temperature [Standard deviation]
        0.8472905,          // Relative humidity [Standard deviation]
        5311.8823           // Pressure [Standard deviation]
    ],
    "loc": [            // Location (only sent when using GNSS devices)
        42.23282,           // Latitude
        -8.72264            // Longitude
    ],
    "loc_sd": [         // Location (only sent when using GNSS devices) [Standard deviation]
        0.014144407,        // Latitude [Standard deviation]
        0.014425586         // Longitude [Standard deviation]
    ],
    "loc_tries": [      // Number of location tries (only sent when using GNSS devices)
        10,                 // Total location requests
        8                   // Locations acquired
    ],
}
```

### Version 1
> [!IMPORTANT]
> Used in firmware version >= `4.0.0`

```json
{
    "schema": 1,        // Payload version
    "ts": 1696934921,   // Unix timestamp
    "bat": 4.167187,    // Battery voltage
    "accel": [          // Acceleration
        -0.0012748645,      // X axis
        -0.2587975,         // Y axis
        -10.163221,         // Z axis
        0.00698272,         // X axis [Standard deviation]
        0.025965577,        // Y axis [Standard deviation]
        0.026446905         // Z axis [Standard deviation]
    ],
    "lux_max": [        // Light (max)
        55544.266,          // Channel 1 (visible)
        42629.668,          // Channel 2 (infrared)
        722.5713,           // Channel 1 (visible) [Standard deviation]
        565.53827,          // Channel 2 (infrared) [Standard deviation]
    ],
    "lux_min": [        // Light (min)
        55544.266,          // Channel 1 (visible)
        42629.668,          // Channel 2 (infrared)
        722.5713,           // Channel 1 (visible) [Standard deviation]
        565.53827,          // Channel 2 (infrared) [Standard deviation]
    ],
    "amb": [            // Ambient parameters
        25.810051,          // Temperature
        68.154015,          // Relative humidity
        100974.91,          // Pressure
        0.59440166,         // Temperature [Standard deviation]
        0.8472905,          // Relative humidity [Standard deviation]
        5311.8823           // Pressure [Standard deviation]
    ],
    "loc": [            // Location (only sent when using GNSS devices)
        42.23282,           // Latitude
        -8.72264,           // Longitude
        0.014144407,        // Latitude [Standard deviation]
        0.014425586         // Longitude [Standard deviation]
    ],
    "loc_tries": [      // Number of location tries (only sent when using GNSS devices)
        10,                 // Total location requests
        8                   // Locations acquired
    ]
}
```
