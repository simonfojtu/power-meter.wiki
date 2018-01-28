
# How to build the Power meter Raspberry PI HAT

## HAT assembly

There are 8 input channels for voltage or current AC or DC measurement. Each channel can be populated with resistors to measure either voltage or current (i.e. voltage over a burden resistor). To measure a 3 phase electrical energy we need 3 voltage channels and 3 current channels.

![Analog frontend](./img/analog_frontend_common.png)

Resistors R4 and R5 set a virtual ground so that both polarities of the input voltage in AC signals can be measured.
Capacitor C4 can be optionally populated to filter noise in the virtual ground.

Resistors R16 and R12 form a voltage divider.

### Voltage measurement

Voltage can be measured directly (R12 left unpopulated, R16 0ohm resistor) or reduced with a voltage divider to reduce the input voltage to the ADC.
Resistor values depend on input peak-to-peak voltage. ADC input voltage range is 0-3.3V.

### Burden resistor for current measurement

Current transformer induces a secondary current proportional to the primary current. The secondary current can be measured as a voltage over a precision resistor R12 (R16 populated with a 0ohm resistor).

### Clamping diodes

These are not required, as the MCP3008 ADC has internal clamping diodes on its input pins.

### SPI chip select.

The Raspberry Pi is equipped with one SPI bus that has 2 chip selects.
You can select which one to use by soldering a 0 ohm resistor in the appropriate place (R? for 0, R? gor 1).

The SPI master driver is disabled by default on Raspbian. To enable it, use `raspi-config`, or ensure the line `dtparam=spi=on` isn't commented out in `/boot/config.txt`, and reboot. If the SPI driver was loaded, you should see the device `/dev/spidev0.0`. For more info see the [Raspberry Pi documentation](https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/README.md)

### EEPROM

The EEPROM and associated passive components are not populated, since the EEPROM is not yet used, but are required by the [RPi hat design guide](https://github.com/raspberrypi/hats/blob/master/designguide.md).

### Connectors

The PCB has dual footprints for the analog connectors, so you can populate them with 2.56mm screw terminals or with audio jack connectors (part number?).

## Voltage frontend assembly

Voltage transformer secondary maximum voltage and transformer output power values are required to compute resistor divider values.

## Raspberry Pi accessories

* 5V power source
* ethernet cable
* SD card with installed [[software]]


Finished power meter installed in a box

![Finished power meter](./img/finished.jpg)
