Temporary information!

# Full Control
```
/*******
 * Hardware GPIO Pin Mapping (just change values but don't comment)
 *******/
#define pinTemperature    2    // read temperature (TSIC)
#define pinRelayHeater    14   // trigger relais used to heat water
#define pinRelayVentil    12   // (ONLYPID=0) trigger relais used to open (three-way) valve
#define pinRelayPumpe     13   // (ONLYPID=0) trigger relais used to activate the water pump

#define pinLed            15   // (ENABLE_HARDWARE_LED=1) Hardware LED (16 is also "free" to use)
#define CONTROLS_CONFIG "3:INPUT_PULLLUP:digital:toggle|0-0:BREWING#0:INPUT_PULLLUP:digital:toggle|0-0:STEAMING#"
```
TODO: 
* GPIO pin available for Hotwater?
*


# other setups....


