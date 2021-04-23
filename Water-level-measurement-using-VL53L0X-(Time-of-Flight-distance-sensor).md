# Hardware
VL53L0X, Time of Flight distance sensor, for example bought here: https://www.az-delivery.de/products/vl53l0x-time-of-flight-tof-laser-abstandssensor

# Hardware Installation
1. This sensor uses I2C, which  
1.1. ESP8266: can be connected (in parallel) to the same SDA and SCK pin used for the display.  
1.2. ESP32: must be connected to any other 2 (SDA/SCL) yet unused PINs, example GPIO17 + GPIO4.
2. It is recommended to stabilize I2C bus using (eg 1kOhm - 4,7kOhm) pull-up resistors.

# Installation
1. Open Arduino-IDE's library manager and install ["VL53L0X" by pololu](https://github.com/pololu/vl53l0x-arduino).
2. Configure userConfig.h
`
TODO
`
3. TBD

