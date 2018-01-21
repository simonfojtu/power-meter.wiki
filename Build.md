
# How to build the Power meter Raspberry PI hat

## HAT assembly

There are 8 input channels for voltage or current AC or DC measurement. Each channel can be populated with resistors to measure either voltage or current (i.e. voltage over a burden resistor). To measure a 3 phase electrical energy we need 3 voltage channels and 3 current channels.

![Analog frontend](./img/analog_frontend_common.png)

Resistors R4 and R5 set a virtual ground so that we can measure both polarities of the input voltage in AC signals.
Capacitor C4 can be optionally populated to filter any noise in the virtual ground.

Resistors R16 and R12 form a voltage divider

### Voltage measurement

Voltage can be measured directly or on a voltage divider to reduce the input voltage to the ADC.

![analog frontend for voltage](./img/frontend_voltage)

Resistor values depend on input voltage range. ADC input voltage range is 0-3.3V. Input voltage is biased at 0.5 VCC (3.3V/2).

TODO: how to calculate resistor values based on input voltage and max power dissipation.

### Burden resistor for current measurement

![analog frontend for current](./img/frontend_current)

TODO: how to calculate resistor value...


### Clamping diodes

These are not required, as the MCP3008 ADC has internal clamping diodes.

### I2C chip select.

Raspberry Pi has 2 chip select lines for its hardware I2C. You can select which one to use by soldering a 0 ohm resistor in the appropriate place (R? for 0, R? gor 1).

### EEPROM

The EEPROM and associated passive components are not populated but required by the [RPi hat design guide](https://github.com/raspberrypi/hats/blob/master/designguide.md).

### Connectors

The PCB has dual footprints for the analog connectors, so you can populate them with 2.56mm screw terminals or with audio jack connectors (part number?).

## Voltage frontend assembly

Voltage transformer secondary maximum voltage and transformer output power values are required to compute resistor divider values.

## Raspberry Pi accessories

* 5V power source
* ethernet cable
* SD card with installed software [[software]]


Finished power meter installed in a box

![Finished power meter](./img/finished.jpg)
