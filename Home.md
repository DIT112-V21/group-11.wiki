### This program is a node.js based software used to add a game experience to the SMCE emulator. 
## Supported gamepads 
* Xbox 360 or newer.
* Dualshock 2 or newer.

## Set up guide


You will need to import the MQTT npm module in order to publish and subscribe to data from the emulator. 

`npm i mqtt --save`

We're using Electron in our software, you need to install the electron modules with the following command line commands 

`npm i -D electron@latest`

## Extra tracks

In order to add the extra tracks, download the files found in the links below. Then place the ".zip" in ./Godot/app_userdata/SMCE/mods. When the SMCE client is started, choose the desired track in the drop down menu. 

Racetrack "LostCity": https://drive.google.com/file/d/1lHe_47g0P4kTZjiYb3MuHVucRUDM6wJ2/view?usp=sharing  (Created by: Johan Axell)

Survival Map: https://drive.google.com/file/d/177es0sBwbxdldIHiEGzbwY_RNfrJIuvE/view?usp=sharing   (Created by: Robin Hansen)

Plank Race: https://drive.google.com/file/d/1eHmO1ZvyJ8qMFUZYMPBYEjsX4qQn7E58/view?usp=sharing   (Created by: Christofer Jidarv)
