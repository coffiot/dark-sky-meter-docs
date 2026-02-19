# Measurement

## WiFi and Cellular

Both connectivity options send data through an **MQTT broker**. The payloads and the diagnostics messages are sent to different topics that can be configured in the user settings.

The output payload is a JSON-formatted string containing the statistics of all the sensors as well as some extra parameters such as battery, timestamp and coordinates (if enabled and available). Similarly, the diagnostics message is a JSON-formatted string.

## LoRaWAN

The payloads and the diagnostics messages are sent to different **frame ports** (fports) that can be configured in the user settings. The packets are equivalent to the ones shown in [WiFi and Cellular](#wifi-and-cellular) but [CBOR-encoded](https://cbor.io/).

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

> [!IMPORTANT]
> To see the exact messages format, check out [payloads](./payload.md).
