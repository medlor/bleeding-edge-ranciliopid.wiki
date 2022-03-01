It is recommended to modify the hardware switches (brew, hotwater, steam) so that they trigger GPIO pins of the ESP32. The PerfectCoffeePid software will then process these triggers and based on `GpioActions` trigger actions like starting the brew.

Details about the irreversible(!) hardware modifications are shown in:
* https://voir.pt/2017/12/30/rancilio-silvia-bezugsschalter-als-softwareschalter-umruesten/
* and the pictures found in https://github.com/medlor/bleeding-edge-ranciliopid/blob/master/pictures/hw-installation/full-control/

The basic idea is:
1. Remove the "old" resistor and the 230V-lightbulb
2. Drill a hole in the back to power-up (<5V) a newly inserted LED (at the place the 230V-lightbulb had been)
3. Put it all together (the springs are annoying) so that the switch works again.
4. Connect the switches pin as well as the LED to the esp32 as shown in the schematic.

The wiring schematic are then described in following files:
* https://github.com/medlor/bleeding-edge-ranciliopid/tree/master/circuit-diagrams/Schematics*.png

| :exclamation:  After modification the hardware-switches MUST not be connected to 230V anymore :exclamation:   |
|-----------------------------------------|