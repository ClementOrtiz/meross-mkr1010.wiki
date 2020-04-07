In SCS.ino programm, <br/>
A button is needed to send ON or OFF query to the plug.<br/>
But we have to be carefull on bounce that generate a standard push button.<br/>

## Why a button "bounce" ?

When you push a button, the contact is not really clear.<br/>
Some artifact will be created when physical metal mecanism are near.<br/>
And it produce a signal like that : <br/>
![graphic](https://www.locoduino.org/local/cache-vignettes/L610xH407/rebonds-b9da9.jpg?1548598604)
<br/>

This may create unwanted ON/OFF capture on Arduino's pin.<br/>

## Goal : Having a clear interpretation of an unbounced signal.
2 solutions :<br/>
- Hardware : adding a ligth capacitor (1µF) to button's pin
- Software : waiting when change is detected to avoid bounced signal

### Hardware Solution
Following this schema (receiving incoming button signal on pin 0):<br/>
![schACondo](https://zupimages.net/up/20/15/00n2.png)<br/>

Adding a capacitor to button's pin will avoid bouncing due to the fact that the capacitor will release it energy when bounce comes.

### Software solution
 Following this schema (receiving incoming button signal on pin 0):<br/>
![schSCondo](https://zupimages.net/up/20/15/qwk8.png)<br/>

Capacitor is removed.<br/>
All the treatment will be on software side.<br/>
When an incomming front is detected, software doesn't change the logical state of the button and wait till a timer is reach.<br/>
When this timer is reach, software confirmed (or not) if the physical state is still changed beware the logical state and change logical state if physical state changement is confirmed.<br/>
Waiting a few millisecond avoid the software to interpret bounce as ON/OFF commands.

## Conclusion
As SCS project need to be as physically as little as possible,<br/>
Software solution seems to be the best solution to avoid surcharging PCB with unneeded componant.