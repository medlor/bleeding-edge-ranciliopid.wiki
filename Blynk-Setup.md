# Blynk App Dashboard
Unfortunately you have to manually build your dashboard (config does not fit in QR code).
Please stick to the following screenshots and use the "virtual pin mapping" as described:

## Blynk application screenshots
[Blynk Short Movie Showcase](https://github.com/medlor/bleeding-edge-ranciliopid/tree/master/blynk/blynk-showcase_v3.1.0.mp4)
<br>
<br>
<p align="center">
<img src="https://github.com/medlor/ranciliopid/blob/master/pictures/blynk-app/blynk_app_status.jpg" height="500">
<img src="https://github.com/medlor/ranciliopid/blob/master/pictures/blynk-app/blynk_app_controller.jpg" height="500">
<img src="https://github.com/medlor/ranciliopid/blob/master/pictures/blynk-app/blynk_app_controller2.jpg" height="500">
<img src="https://github.com/medlor/ranciliopid/blob/master/pictures/blynk-app/blynk_app_preinfusion.jpg" height="500">
</p>


## Blynk Pin Mapping
- Tab "Status":
```
  On/OFF (Type: Styled Button) := V13
  EspressoReady (Type: Led) := V14
  TargetTemp (Type: Numeric Input) := V7
  CurrentTemp (Type: Labeled Value) := V2
  HeaterPower := V23
  Temperature Error := V11
  Temperature Change (last 10 sec) := V35
  Profile := V3
  Brewing := V101
  Steaming := V103
  Cleaning := V107
  Sleeping := V110
  CurrentTemp/TargetTemp (Type: SuperChart) := V2/V7
  HeaterPower := V23
  Water Temp changes :=V35
```
- Tab "PID Controller":
```
  Interzone P := V4
  Interzone I := V5
  Interzone D := V6
  Outerzone P := V30
  Outerzone I := V31
  Outerzone D := V32
  BrewPower   := V36
  SteadyPower := V41
  SteadyPower Offset Time := V43
  SteadyPower Offset Power := V42
  StartTemp := V12
  Brew Detection Temperaturdrop := V34
  BurstShot (Type: Button) := V40
  BurstPower    := V44
  PowerOffTimer :=V45  (read-only, pull)
  TargetTemp Steam (Type: Numeric Input) := V50

```
- Tab "Preinfusion + Cleaning":
```
  Brew Time := V8
  Preinfusion Time := V9
  Preinfusion Pause := V10
  Cleaning Cycles := V61   (read-only, pull)
  Cleaning Interval:= V62  (read-only, pull)
  Cleaning Pause := V63    (read-only, pull)
```

## Alternative way to clone blynk app dashboard (experimental)
- Login to your server on which blynk is installed
- install the programm jq (should be included in any distribution)
- Shutdown blynk Service
- Search for file in blynk/data which looks like <email>.Blynk.user. This is the config file. Make a backup of this file.
- Download this project's config [rancilio_v2.json](https://github.com/medlor/ranciliopid/blob/master/blynk/rancilio_v2.json) and put it in the same folder as the config file.
- Execute following command in this folder:
  ```
  jq --argjson blynkInfo "$(<rancilio_v2.json)" '.profile.dashBoards += [$blynkInfo]' YOUR_EMAIL.Blynk.user
  ```
- Startup blynk service
- Open App, Search newly create project, Open the "Project Settings" then devices-> Master -> Master and Press "Refresh Token". Use this token in the rancilio software as auth token.