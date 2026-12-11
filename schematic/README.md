# Wiring schematic

[Back to Moto GPS Display](../README.md) · [Bill of materials](../bom/README.md)

The ESP32 uses its hardware SPI lines for the 7-pin 3.3 V TFT. Power enters through the DevKit's USB connector.

[![Open full-size wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| GPIO18 / GPIO23 | TFT SCL / SDA | SPI clock and MOSI. These TFT labels indicate SPI. |
| GPIO27 / GPIO26 | TFT RES / DC | Reset and data/command |
| ESP32 3V3 / GND | TFT VCC / GND | 3.3 V module and common return |
| ESP32 3V3 | TFT BLK | Use a module with onboard backlight current limiting or an enable input |
| Power bank USB | ESP32 USB | 5 V via the development board |

## Wiring checks

- Pick the seven-pin module with no exposed CS and configure the driver accordingly. Check the actual pin order and backlight circuit before connecting power. [ST7789 module reference](https://store.easyware.id/produk/lcd-tft-ips-13-inch-240x240-st7789-spi-7-pin-display-warna-65k-layar-esp32-arduino/)
- Use the GPIO numbers printed on your ESP32 board. [Espressif ESP32 DevKit reference](https://docs.espressif.com/projects/esp-idf/en/v5.0.4/esp32/hw-reference/esp32/get-started-devkitc.html)
