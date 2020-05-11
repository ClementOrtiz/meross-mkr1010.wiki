In SCS.ino programm, <br/>
A button is needed to send ON or OFF query to the plug.<br/>
But we have to be carefull on bounce that generate a standard push button.<br/>

## Why a button "bounce" ?

When you push a button, the contact is not really clear.<br/>
Some artifact will be created when physical metal mecanism are near.<br/>
And it produce a signal like that : <br/>
![graphic](https://www.locoduino.org/local/cache-vignettes/L610xH407/rebonds-b9da9.jpg?1548598604)
<br/>
Picture from "[locoduino](https://www.locoduino.org/spip.php?article74)" where you can find a good french explanation of how to use a push-button.

This may create unwanted ON/OFF capture on Arduino's pin.<br/>

## Goal : Having a clear interpretation of an unbounced signal.
2 solutions :<br/>
- Hardware : adding a ligth capacitor (1µF) to button's pin
- Software : waiting when change is detected to avoid bounced signal

Following schemas are based on [Official electric schema](https://github.com/AIREL46/SCAO/raw/master/kicad/e-p-wifi-shield/e-p-wifi.png)

### Hardware Solution
Following this schema (receiving incoming button signal on pin 20):<br/>
![schACondo](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/boutonSchemaAvecCondo.png?raw=true)<br/>

Adding a capacitor to button's pin will avoid bouncing due to the fact that the capacitor will release it energy when bounce comes.

### Software solution
 Following this schema (receiving incoming button signal on pin 20):<br/>
![schSCondo](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/boutonSchemaSansCondo.png?raw=true)<br/>

Capacitor is removed.<br/>
All the treatment will be on software side.<br/>
When an incoming front is detected, software doesn't change the logical state of the button and wait till a timer is reach.<br/>
When this timer is reach, software confirmed (or not) if the physical state is still changed beware the logical state and change logical state if physical state changement is confirmed.<br/>
Waiting a few millisecond avoid the software to interpret bounce as ON/OFF commands.


By empiric testing, i found that a 20ms is enougth for my button, it can be adapt on your button if needed.

## Conclusion
As SCS project need to be as physically little as possible,<br/>
Software solution seems to be the best solution to avoid surcharging PCB with unneeded componant.<br/>
You can find this implementation in [library SoftUnbouncedPushButton](https://github.com/ClementOrtiz/meross-mkr1010/wiki/Library-SoftUnbouncedPushButton)