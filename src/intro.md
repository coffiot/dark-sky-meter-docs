# Dark Sky Meter
Dark Sky Meter is an Open Hardware low-cost night sky sensor that measures light levels as well as several ambient parameters.

## Features
* Measures **light intensity** ([TSL2591](https://ams.com/documents/20143/9331680/TSL2591_DS000338_7-00.pdf))
* Measures _ambient_ (inside the enclosure) **temperature, humidity and pressure** ([BME280](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf))
* Measures acceleration –and thus pointing- ([ADXL345](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345-EP.pdf))
* Powered by **solar panels** and **batteries**
* Multiple connectivity options:
    * **WiFi** ([ESP32-C3](https://www.espressif.com/en/products/socs/esp32-c3))
    * **Cellular**, LTE-M or NB-IoT with 2G fallback ([Quectel BG95](https://www.quectel.com/product/lpwa-bg95-cat-m1-cat-nb2-egprs-series/))
    * **LoRaWAN**, compliant with spec 1.0.3 specification ([RAK3172](https://www.rakwireless.com/en-us/products/lpwan-modules/rak3172-wisduo-lpwan-module))
* **User configurator** available through WiFi AP
* 1x buzzer, 1x RESET button and 1x USER button
* **Low power** software features:
    * Stops using networking if voltage is too low, resumes operation once battery is charged
    * Stores data in RAM, only to be sent in groups
    * Capable of using different sampling rates at day and night
* Aimed at **scientific use cases**:
    * Each sample contains the mean and standard deviation of a set of measurements
    * Laboratories can calibrate the light sensor value for each device individually

## Contributing
TBD

## License
[![license](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://gitlab.com/scrobotics/optical-makerspace/dark-sky-meter-fw/-/blob/master/COPYING)

This tool is released under the MIT license, hence allowing commercial use of the library. Please refer to the [COPYING](https://gitlab.com/scrobotics/optical-makerspace/dark-sky-meter-fw/-/blob/master/COPYING) file.
