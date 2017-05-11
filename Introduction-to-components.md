## Temperature sensor: TMP GZ36

This temperature sensor is wired in the same way as other sensors. It is not a resistor. There have 3 pins on each sensor. The left and right pins are 5V and ground. The middle pin is output voltage. The output voltage will increase at a known rate if the temperature increases.

       Temp in °C = [(Vout in mV) - 500] / 10

More information: [https://learn.adafruit.com/tmp36-temperature-sensor/overview](https://learn.adafruit.com/tmp36-temperature-sensor/overview)


***


## Photocell
Photocells are sensors that allow you to detect light. They are  basically a resistor that changes its restorative value (in ohms Ω) depending on how much light is shining onto the squiggly face. The more light it get, the lower restorative value it has.

More information:[https://learn.adafruit.com/photocells/overview](https://learn.adafruit.com/photocells/overview)


***


## JoyStick
JoyStick i used in this project has 5 pins: 5V, ground and 3 analog input pins. For the output pins, they are horizontal pin, vertical pin and switch pin. The output horizontal pin refer to horizontal axis, if the joystick move to the end of left, the output of horizontal pin is 0. If the joystick move to the end of right, the output of horizontal pin is 1023. For vertical pin, its output is 0 at top and 1023 at bottom. For the switch pin, if it is unpressed, its output value is close to 1023. When it is pressed, its output value is close to 0.

More information: [https://www.arduino.cc/en/Tutorial/JoyStick](https://www.arduino.cc/en/Tutorial/JoyStick)


***



## Full color LED
Full color LED has 4 pins. The longest pin is connected to ground and the other three are digital input pins. The range of input is from 0 to 255. Those three pins refer to red, green, blue, respectively. With different input combination, the LED can display any color.

More information: [https://learn.adafruit.com/adafruit-arduino-lesson-3-rgb-leds/overview](https://learn.adafruit.com/adafruit-arduino-lesson-3-rgb-leds/overview)
