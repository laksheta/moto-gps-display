# Moto GPS Display

A handlebar display that shows a large next-turn arrow and distance. The phone calculates the route and sends the current maneuver over Bluetooth Low Energy to an ESP32. Parts for the base build cost about **Rp176.000–285.000** before shipping and tools.

[![Motorcycle handlebar display receiving turn instructions from a phone over Bluetooth Low Energy](visuals/overview.svg)](visuals/README.md)

## Project files

- [Visual overview](visuals/README.md) of the phone-to-display connection and handlebar setup
- [Bill of materials](bom/README.md) with quantities, prices, and purchase links
- [Wiring schematic](schematic/README.md) for the ESP32, display, and USB power
- [LTspice simulation](schematic/ltspice/README.md) of the display’s power circuit, with a screenshot and reference measurements

## First build

Start with simulated turn instructions. Live navigation needs a phone app or a companion bridge with access to turn-by-turn events and support for writing the BLE characteristic.

1. Power the ESP32 from a USB power bank and bring up the ST7789 with a solid-color screen test. Confirm backlight behavior and screen orientation.
2. Implement a writable BLE GATT characteristic for the three-byte payload described below. Test it from a BLE client while stationary.
3. Connect a compatible routing source. Refresh the current maneuver about once a second. Clear the arrow on disconnect, explicit clear or five seconds without a valid packet.
4. With the motorcycle parked, verify that the enclosure and tether cannot foul the steering, controls, cables or instruments through full steering travel. Test readability and mounting before riding. Make adjustments while stopped.

### BLE test payload

Byte 0 is the maneuver (`0` clear, `1` straight, `2` left, `3` right, `4` U-turn). Bytes 1–2 are the remaining distance in meters as an unsigned 16-bit little-endian integer. `03 5E 01` displays a right turn in 350 m. Reject invalid sizes and unknown maneuver values. Use a custom service/characteristic UUID pair and share the same pair with the phone bridge.
