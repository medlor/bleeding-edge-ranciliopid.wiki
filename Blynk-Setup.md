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
Current mappings can be found in the [source code](https://github.com/medlor/bleeding-edge-ranciliopid/blob/18a2fe3028311e9a963cc1ff8dc049f0ee41b62b/rancilio-pid/rancilio-pid.ino#L530)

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