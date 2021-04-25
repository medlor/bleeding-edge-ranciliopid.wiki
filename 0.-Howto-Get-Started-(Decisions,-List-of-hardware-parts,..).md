**This page is work in progress.**

**Attention**
Your are modifying electric circuits driving mains voltage (230V). Mains voltage might be deadly when touched, so take all safety measures. Most of all remove the power plug before opening the case! You act at your own risk and are responsible for the any damages to yourself or any other.

# First you need to decide which hardware-modification is fine for you:
1. `PidOnly`: This is the most basic modification in which only the heater is controlled by the esp.
2. `Standard`: In this modification in addition to the heater, "brewing" is also controlled by the esp which allows pre-infusion (by cutting the "hardware-button switched" power to the valve and the pump on demand).
3. `FullControl`: (ESP32 only) All functionality is directly controlled by the esp. This allows full customization and implementation of any feature. Also all functionality can therefore remotely be activated/deactivated. The ESP32 can run 24/7 if required.

## Feature comparison
| Feature       | PidOnly | Standard | FullControl |
|:------------- |:-----:  |:-----:   |:-----:      |
bla | :x: | :+1: | :heavy_check_mark: | 



# Note about Rancilio Silvia 5e+:
Because the space in the machine in scarce and the automatic power-off after 60min is a pain, we recommend to replace the original Silvia5E power button (which is a trigger) with the [original Silvia<5 power button](https://www.sf-ersatzteile.de/kaffeemaschinen-ersatzteile/rancilio/silvia/schalter-ein-aus-fuer-rancilio) (which is a toggle!!). This costs around 8€. You are then able to remove the "[rancilio's logic box](https://www.sf-ersatzteile.de/kaffeemaschinen-ersatzteile/rancilio/silvia/elektronik-fuer-rancilio-miss-silvia)" in the back of the machine. (Optionally you can open the Silvia5E power button case, remove one spring so that the button can be used as a toggle. But then you are missing the build-in LED which is very handy to see that the machine is powered up.)

# Hardware parts
A quite good maintained list of required parts for `PidOnly` and `Standard` modification can be found at [rancilio-pid](https://manual.rancilio-pid.de/de/bestellliste.html). The list is based on a ESP8266 (nodemcu).

Additionally following parts might be required:

1. Optional but recommended: ESP32 instead of ESP8266
2. BreakoutBoard or readily made available "rancilio-pid" PCB for ESP8266 (go to [rancilio-pid chat](https://chat.rancilio-pid.de/) and PN @toppo78 on how to get one).

***

```
What to buy (Bill of Materials) - everything I will need regardless of the type of modification
    - 5V 3A PSU (for example MeanWell RS-15-5)
    - ESP32 dev board
    - ...
    Optionals
        Standard mod
            - whatever is needed for that with examples of products I can just google and order
        Full control
            - everything in Standard mod
            - whatever is extra for Full control
```



***
Disclaimer
THIS SOFTWARE AND GUIDES ARE PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.