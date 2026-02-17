# How to update the firmware
## Over-the-Air
> ⚠️ **Warning**
> 
> Make sure the External WiFi credentials were properly configured. Check ["How to configure"](./configure.md).

1. Check ["How to configure"](./configure.md) section to enter configuration.
2. Access the OTA page.

![darksky_ota_config.png](../assets/darksky_ota_config.png)

3. Paste the firmware URL.
4. Wait until it's done (it may take a couple of minutes).

## Wired (developers)
1. Wire ALL the pins in the J1 connector to an USB-to-serial adapter. Check the wiring in ["How to debug"](../advanced.md#how-to-debug).
2. Install [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/esptool/index.html).
3. Erase the flash memory sections that contain the *old* image

```bash
esptool.py erase_region 0x10000 0x3e0000  # erase ota_0 and ota_1 partitions
```

4. Flash the *new* image

```bash
# flash ota binary to ota_1 partition
esptool.py write_flash 0x10000 [ota_image.bin]

# flash full binary
esptool.py [--baud 2000000] write_flash 0x0 [full_image.bin]
```
