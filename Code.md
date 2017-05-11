## Interrupts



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