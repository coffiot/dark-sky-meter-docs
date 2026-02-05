# Advanced
## How to debug
The easiest way to debug any issue is to check the logs through the serial port. You will need:

1. An [USB-to-serial adapter](https://en.wikipedia.org/wiki/USB-to-serial_adapter).
2. A serial monitor such as picocom (Linux), [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or [webserial.io](https://webserial.io/) (works on Chromium-based web browsers only).

Connect GND, TX and RX to Dark Sky's J1 and set the baudrate of the serial monitor to **115200**.

> :information_source: **Info**
>
> RX from one device should go to the TX of the other, and vice-versa. See diagram below.

> :information_source: **Info**
>
> RTS and DTR are not necessary to read the logs. Use them when trying to flash a new firmware only.

![dark_sky_pinout_v4r0.png](./assets/dark_sky_pinout_v4r0.png)

## Hardware manufacturing test
The source code is located in [examples/manufacturing.rs](https://gitlab.com/scrobotics/optical-makerspace/dark-sky-meter-fw/-/blob/master/examples/manufacturing.rs). It checks if the I2C sensors respond (BME280, TSL2591 and ADXL345), if the battery voltage is within range. It can also optionally verify if the cellular modem responds and the SIM card holder was properly soldered.

1. Generate the binary
```bash
cargo build --example manufacturing [--features cellular]
espflash save-image --chip esp32c3 --merge --partition-table partitions.csv target/riscv32imc-esp-espidf/debug/examples/manufacturing manufacturing_test_full.bin
```

2. Flash the provided binary
```bash
esptool.py --baud 2000000 write_flash 0x0 manufacturing_test_full.bin
```

3. The results are announced with the buzzer
    * Fast beeps -> PASS
    * Slow beeps -> FAIL

> :information_source: **Info**
>
> Details of the results can be accessed through serial console.

```
[... some ESP32 logs here ...]

I (420) manufacturing: Testing battery...
I (430) manufacturing: Battery PASS!
I (430) manufacturing: Testing TSL2591...
I (440) manufacturing: TSL2591 PASS!
I (440) manufacturing: Testing BME280...
I (460) manufacturing: BME280 PASS!
I (460) manufacturing: Testing ADXL345...
I (460) manufacturing: ADXL345 PASS!
I (460) manufacturing: Testing Quectel BG95...

[... some AT commands here ...]

I (11610) quectel_bg9x::cellular: SIM Ready
I (11620) manufacturing: SIM card holder PASS!
```

You can remove the Flash contents with:
```bash
esptool.py erase_flash
```
