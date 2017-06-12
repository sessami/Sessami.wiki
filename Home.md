# Introduction
Sessami software is a open source IoT smart thermostat.
# Outline
Compile Guideline  
Software structure  
CAP1114  
UI  

## Guideline of Compile from clone
1. Install External Libraries  
    - [TimeLib](https://github.com/PaulStoffregen/Time)
    - [ArduinoJson](https://github.com/bblanchon/ArduinoJson)
    - [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library)
    - [Adafruit ILI1934](https://github.com/adafruit/Adafruit_ILI9341)
2. Copy [lib] to \Documents\Arduino\libraries and rename it as Sessami.  
3. Open [main]\main.ino
4. Upload code to esp8266

# Sessami Software
The software is construct by 
## Folder Structure
[hardware design]  
[lib]   
├ [examples]   
└ [Fonts]  
[main]  
└ [data]  
[ref]  
└ [PCB_v1]  