# CAP1114 for Arduino ESP8266 
Library version v2.3.0

This a library for CAP1114. It divided into three class:  
## CAP1114_Driver  
-------------  
This is a simple driver class containing functions to read/write register through SMBus and saved the register values as static variable. Each bit or group of bits are defined according to the data sheet of CAP1114. Set the register of CAP114 by calling Set functions with appropriate parameters. Get the register value by calling Get functions. This class is not related to hardware design of Sessami.

## CAP1114_Button  
-------------  
This is a object class specified for Sessami project. The button object contain buttons state. This class redefined the sensor pin with respect to Sessami hardware design. The class implemented with held count and hold count and detect if any or multi button(s) pressed. The controller can get the held and hold time of each button.  
CAP1114_LED //Specific functions of LED driver for Sessami project  


## Block Diagram
![Test](https://raw.githubusercontent.com/sessami/Sessami/master/main/data/01d.bmp)
## Reference