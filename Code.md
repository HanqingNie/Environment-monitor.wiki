## Interrupts
                 attachInterrupt(digitalPinToInterrupt(setCurrent),current,RISING);
                 attachInterrupt(digitalPinToInterrupt(setByHand),byHand,RISING);

attachInterrupt(digitalPinToInterrupt(),ISR,mode) is a function to interrupt the current task immediately and run specified function.

                                      digitalPinToInterrupt()

This part is set up which pin you want to use for interrupt. 
Note: For Arduino UNO R3, the only 2 pins can be used for interrupt are 2 and 3. **Other pins don't work!**

                                              ISR

ISR is the function you want to call when interrupt occurs. 
Note: this function must take no parameters and return nothing.

                                              mode
mode is the condition to decide when the interrupt occurs. There have 5 mode in total: RISING, FALLING, HIGH, LOW, CHANGE. You can choose most applicable one to use.

More information: [https://www.arduino.cc/en/Reference/attachInterrupt](https://www.arduino.cc/en/Reference/attachInterrupt)


***


## State machine
In this project, I used state machine to code the program. I have 7 states in my state machine. The logic, states and conditions are shown in the picture below.
![](https://github.com/HanqingNie/Environment-monitor/blob/master/State%20machine.png?raw=true)

In the ST state, we used LCD screen to display the temperature and light value we measured. Since there have 4 cases that the system will give warning:

             1. temperature is too high
             2. temperature is too low
             3. light is too high
             4. light is too low

So, in state TH and TL, we call a function tmp_warn, in state LH and LL, we call a function light_warn. 