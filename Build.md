# How to build the Power meter Raspberry PI hat

## HAT assembly

### Voltage divider for voltage measurement

![analog frontend for voltage](./img/frontend_voltage)

Resistor values depend on input voltage range. ADC input voltage range is 0-3.3V. Input voltage is biased at 0.5 VCC (3.3V/2).

TODO: how to calculate resistor values based on input voltage and max power dissipation.

### Burden resistor for current measurement

![analog frontend for current](./img/frontend_current)

Finished power meter installed in a box

![Finished power meter](./img/finished.jpg)
