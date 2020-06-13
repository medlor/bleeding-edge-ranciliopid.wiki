# Debugging Howto
1. Enable debugging
   - Open your userConfig.h file and uncomment following line:
   ```
   #define DEBUGMODE
   ```
1. Getting debug logs
   - on windows
     - Download [putty](https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe) for windows or use telnet in linux to connect to port 23 of the rancilio-maschine's IP-address:
       <p align="center">
       <img src="https://github.com/medlor/ranciliopid/blob/master/pictures/putty/putty.jpg" height="300">
       </p>
   - on linux
     ```
     sh> $ telnet rancilio-ip-address 23
     ```
   - on andriod, following apps are recommended
     - [Fing](https://play.google.com/store/apps/details?id=com.overlook.android.fing)
     - [JuiceSSH](https://play.google.com/store/apps/details?id=com.sonelli.juicessh)
     - Just open Fing, search for your "rancilio device" as defined in userConfig.h's HOSTNAME, then press on the device -> "Offene Ports finden" -> "Porr 23" -> "Verbinden mit Telnet-Client"
     - To export the protocol just long press on one of the log-lines and choose "save/share".
   - with Web-Browser
     - Open the file ```rancilio-pid\src\RemoteDebugApp\index.html``` with firefox/chrome and enter your rancilio-ip in the upper left field.
1. Explanation of the PID log line
   ```
   [0m(D p:^5000ms) 435 Input= 93.46 | error= 0.54 delta= 2.45 | Output= 27.88 = b:52.10 + p: 0.86 + i: 0.00( 0.00) + d:-25.09
   ```
   - 435 := Time since power-on of the arduino (in seconds)
   - Input= 93.46 := Current temperature
   - error= 0.54  := Temperature difference calculated by (target_temp - current_temp)
   - delta= 2.45  := Change in temperature in the last 10 seconds
   - Output= 27.88 := Heater Power (in percent)
     which is calcucated by the sum of:
     - b: 5.10        := steadyPower (in percent)
     - p: 0.86        := PID Kp (in percent)
     - i: 0.00( 0.00) := PID KiSum (KiLast) (in percent)
     - d:-25.09       := PID Kd (in percent)
1. If you need help or have questions, just send me the logs in the [rancilio-pid chat](https://chat.rancilio-pid.de/).