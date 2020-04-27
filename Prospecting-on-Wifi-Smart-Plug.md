![SCS](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/SCS_schematic.png)

Today, to work with a Meross'plug, we need to :<br/>
- Fully connect the plug with a smart phone app
- Install all needed software on a computer
- launch a sniffing of smartphone/e-rupteur's communication
- Identify tokens
- Wrote token's to Arduino MKR Wifi 1010's "ino" code
- Compile and Upload the code

In this documentation we'll focus on e-rupteur's side. And try to find the simpliest way (depending on hardware's plug) to initiate a communication between e-rupteur and e-poignée.

This e-rupteur needs some prerequisites : 
- Being at least > 3000W Power
- Supporting European reglementations
- Being easy to communicate with Arduino MKR Wifi 1010



## SONOFF's Plug
I have this french youtubers in favorites and fall on a video that talk about hacking this SONOFF module :<br/>
[https://www.youtube.com/watch?v=3aLcRPbp1As](https://www.youtube.com/watch?v=3aLcRPbp1As)

This plug is based on a [ESP8266 micro-controller](https://fr.wikipedia.org/wiki/ESP8266). It's largely used in IOT domain today.<br/> 
Here is a good french explaination and tutorial on [what is an ESP8266](https://f-leb.developpez.com/tutoriels/arduino/esp8266/debuter/)<br/>
This video explains how to firstly flash an open source firmware called [Tasmota](https://tasmota.github.io/docs/About/) on the ESP8266 and then explains all connections that you need to make it run and drive it from an outside component.

![sonoff](https://cdn1.planete-domotique.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/s/o/son_basiconoff_1_1.jpg)

This SONOFF plug complete all the prerequisite (The one used in video is a 10A, but exists also in 16A).
- [Amazon](https://www.amazon.com/Sonoff-R2-Energy-Monitoring-Consumption/dp/B07LDWD1BD/ref=sr_1_11?dchild=1&keywords=sonoff+15a&qid=1586866229&sr=8-11)
- [Official SONOFF site](https://sonoff.tech/product-category/wifi-diy-smart-switches)

To do this "hack" we'll need 
- some male-pin to solder into the plug : [like this ones](https://www.amazon.fr/ROUHO-2-54Mm-Single-Arduino-Prototype/dp/B07WLKRX1F)
- a FTDI interface : [like this one](https://www.amazon.fr/AZDelivery-Adaptateur-FT232RL-Arduino-Adapter/dp/B01N9RZK6I/ref=sr_1_4?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=usb+serie+arduino&qid=1579109482&sr=8-4) that we connect [like this](https://lesfrerespoulain.fr/flasher-son-sonoff/)
Be aware that Sonoff pcb need to be powered with a 3.3v but computer deliver a 5v on it's USB port.<br/>
With the previous FTDI, we can change the voltage delivred.<br/>
![deliveryVOltage](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/deliveryVoltage.png)

![FTDI on SmartPlug](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/programmingSonoff.png)

When smart plug is ready (as shown in the video), you simply have to send an HTTP request to the plug to make it switch ON or OFF.<br/>
This HTTP query will be like this : http://ip_of_plug/?on=true

As this, the initialisation's step will be as following :
- Flash firmware on plug
- Initialise plug

And that's all!<br/>
Arduino's ino already has a functionality to detect a plug with it's lan's name.<br/>
Query no needs token to be sniffed, etc...

## Interesting links :
- [How to flash ESP8266 with Arduino IDE](https://www.fais-le-toi-meme.fr/fr/electronique/tutoriel/programmes-arduino-executes-sur-esp8266-arduino-ide)
- [Official Tasmota git repository](https://github.com/arendst/Tasmota)
- [Initialising ESP8266](https://tasmota.github.io/docs/Getting-Started/)
