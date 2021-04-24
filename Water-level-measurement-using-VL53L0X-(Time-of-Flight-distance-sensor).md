# Hardware
VL53L0X, Time of Flight distance sensor, for example bought here: https://www.az-delivery.de/products/vl53l0x-time-of-flight-tof-laser-abstandssensor
Currently one sensor is supported.

# Hardware Installation
1. This sensor uses I2C, which  
1.1. ESP8266: can be connected (in parallel) to the same SDA and SCK pin used for the display.  
1.2. ESP32: must be connected to any other 2 (SDA/SCL) yet unused PINs, example GPIO17 + GPIO4.
2. It is recommended to stabilize I2C bus using (eg 1kOhm - 4,7kOhm) pull-up resistors.

# Installation
1. Open Arduino-IDE's library manager and install ["VL53L0X" by pololu](https://github.com/pololu/vl53l0x-arduino).
2. Configure userConfig.h
```
/*******
 * Water level measurement
 *******/
#define WATER_LEVEL_SENSOR_ENABLE 1        // 0=Off (default), 1=On  (only VL53L0X supported)
#define WATER_LEVEL_SENSOR_SDA  17         // (ESP32 only: dedicated I2C bus required) | ESP8266: value does not matter
#define WATER_LEVEL_SENSOR_SCL   4         // (ESP32 only: dedicated I2C bus required) | ESP8266: value does not matter
#define WATER_LEVEL_SENSOR_LOW_THRESHOLD 200  //use ENABLE_CALIBRATION_MODE=1 to manually determine correct value (in mm). If measurement is > than this number, the system determines low water.
```

# Configuration
1. Fill your water tank to the level you want to get notified.
2. Set `#define ENABLE_CALIBRATION_MODE 1`, upload sketch.
3. Open [debug log](https://github.com/medlor/bleeding-edge-ranciliopid/wiki/Debugging-Howto)
4. Write down the measured distance as mentioned in such log lines:
```
WATER_LEVEL_SENSOR: 211 mm (low_threshold: 200) (took: 1 ms)
```
5. Use measured distance in `#define WATER_LEVEL_SENSOR_LOW_THRESHOLD 211`

# Notify
If water is below the measured distance a warning will be printed on the display and debug logs.
The water level is checked every 10 seconds.

