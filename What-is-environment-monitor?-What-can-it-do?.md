# What is environment monitor?

![](https://github.com/HanqingNie/Environment-monitor/blob/master/Environment%20monitor.jpg?raw=true)

    * The picture above is the completed environment monitor. It can keep measuring the temperature and light around you. At the beginning, it has a comfortable value for temperature and light, which is best for your situation.The comfortable value can be changed in two ways. One is using a reset button to read the current temperature and light and save them as comfortable value. The other way is adjust by hand. With another button, you can enter set up mode. In this mode, you can move the joystick to adjust the comfortable value.

*     when comfortable value is set, the system will keep monitoring temperature and light. Once the measured value is too high or too low from comfortable value (the max difference is 5 degree for temperature, 100 for light), the system will give warning by ringing a piezo.

*     For the display, there have two ways to show the current status. One is the LCD screen. The LCD screen will keep refreshing and displaying the newest data from the sensors. The other way is a full color LED light. This light is designed for temperature part. Its color can change smoothly. If the current temperature is closer to the high edge, the full color LED will be more like red and if the current temperature is closer to low edge, the full color LED will be more like blue.