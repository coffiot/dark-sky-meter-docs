# FAQ
> :warning: **Warning**
> 
> There are long periods of time without any data

You may have disabled *day_time_sampling*. Open the configurator and check the settings.

> :warning: **Warning**
> 
> I don't see any data coming in

* If **Dark Sky WiFi** open the web configurator and check the WiFi credentials.
* If **Dark Sky Cellular**, open the web configurator and check the APN credentials. Make sure the SIM card is inserted.

> :warning: **Warning**
> 
> Part of the data is empty (e.g. I don't see any temperature value)

Your hardware may be broken. Please contact support.

> :warning: **Warning**
> 
> My photometer beeps from time to time

Starting hardware v3r0, the LED was replaced by a buzzer.
* **1 beep**: entering sleep mode until dawn (daytime sleep)
* **2 beeps**: first loop (or unexpected reset)
* **3 beeps**: starting configuration mode

> :warning: **Warning**
> 
> The payload doesn't contain the device ID

The ID is appended to the topic set by the user in the configuration. The full topic's format is `{configured_topic_prefix}/{device_id}`.
