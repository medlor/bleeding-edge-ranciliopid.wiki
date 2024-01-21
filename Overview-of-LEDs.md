
Use at your own risk, main voltage in use. Dont mix 230V lamps with 3V LEDs and take care about the cabling!

Overview of LEDs:
- POWER_LAMP (230V, Silvia <5e): untouched, lightens when there is 230V power available and the power switch toggle is "on". 
- POWER_LED (3.3-12V, Silvia >=5e): Previously connected to the native controlboard, now directly controlled as HARDWARE_LED.
- HARDWARE_LED (config.h's pinLed): Used for reporting of status , like brew ready, stream Ready, etc
- HEATER_LAMP (230V!): untouched, lightens when heater curcuit is powered
- 3xSwitch LEDs: See https://github.com/medlor/bleeding-edge-ranciliopid/wiki/Modifcation-of-the-original-hardware-switches-to-trigger-actions 


Note: Having a Silvia >=5e, you need to replace the native trigger switch with a toogle switch (like the original Silvia <5e switch, https://www.sf-ersatzteile.de/kaffeemaschinen-ersatzteile/rancilio/silvia/schalter-ein-aus-fuer-rancilio-silvia)
