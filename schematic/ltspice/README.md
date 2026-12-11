# Motorcycle GPS display - power rails in LTspice

[Back to wiring and pin connections](../README.md)

[Open or download the editable .asc](display-power.asc)

[![Schematic open in LTspice](screenshot.jpg)](screenshot.jpg)

## Run the simulation

Open the schematic in LTspice and click **Run**. Click a labeled wire to plot its voltage or a component to plot its current. The built-in measurements appear in **View → SPICE Error Log**.

A 5 V power bank supplies an assumed 0.35 Ω cable loop. A simplified 3.3 V regulator has 250 mV dropout and an effective output resistance of 0.25 Ω. Vsense measures current delivered to the 3.3 V rail. The input current follows that measurement with an illustrative 5 mA regulator quiescent current.

Probe V(USB_BOARD) and V(TFT_3V3). The ESP32 load steps from 60 to 210 mA at 10 ms. The TFT backlight is approximated by a 180 Ω load. BLE, SPI and the display controller are covered in the wiring and firmware design.

## LTspice 26.2.1 reference run

The load step measured a minimum of 4.918 V at the board’s USB input and 3.243 V on the 3.3 V rail.
