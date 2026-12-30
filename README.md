# Moto GPS Display

A motorcycle handlebar display design for the next turn and remaining distance. A phone calculates the route and sends the current maneuver over Bluetooth Low Energy to an ESP32 connected to an ST7789 display.

[![Motorcycle handlebar display receiving turn instructions from a phone over Bluetooth Low Energy](visuals/overview.svg)](visuals/README.md)

## Status

The display layout and BLE message format are documented, and the power circuit is modeled in LTspice. Hardware validation starts with simulated maneuvers. Live navigation requires a compatible phone app or bridge.

## Project files

- [Visual overview](visuals/README.md)
- [Wiring schematic](schematic/README.md)
- [LTspice power model](schematic/ltspice/README.md)
- [Build and test plan, including the BLE payload](tests/README.md)
- [Bill of materials](bom/README.md)

---

**Created by** kl · [krishnalaksheta@gmail.com](mailto:krishnalaksheta@gmail.com)  
**Generated with** AI: Codex (OpenAI), Gemini (Google)
