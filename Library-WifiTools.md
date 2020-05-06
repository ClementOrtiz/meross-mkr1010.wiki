WifiTools is a library that I've made to simplify things around Wifi and Network.<br/>
It's designed to work on an Arduino Wifi MKR 1010.

It provide a few functions :
- `connectToWifi` to connect the MKR to your local Wifi
- `checkConnection` to verify that MKR still connected to Wifi and relaunch connection if not
- `hostByName` to retrieve the IP of a named device
- ... some functions to print network information on serial port

## connectToWifi()
This function main's goal is to connect the MKR to a Wifi hotspot, but it also add some security test.<br/>
Firstly, it's testing if the module providing Wifi is recognize by the MKR. If not, program stop.<br/> 
Then it test if the firmware installed on the MKR is up to date. If not, program stop.<br/>
Finally, it launch the connection to the Wifi.

## checkConnection()
This function main's goal is to test if MKR still connected to Wifi.<br/>
Make it launch on every loop of the `loop()` part of your `.ino` file.<br/>
A counter is increased to realise the checkup every 1000 loop.<br/>
At this point, the function verify the connection status and relaunch it if the connection is down.

## hostByName()
This function is a simple repeat of the `hostByName()` function of the `WiFi` library.<br/>
I've add some tricks to know if the IP was found or not, and some text print on serial if asked.

