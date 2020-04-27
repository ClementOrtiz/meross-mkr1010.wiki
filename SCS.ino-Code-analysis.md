This wiki is made to explain the [SCS.ino](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/src/SCS/SCS.ino) file.<br/>
This file is the starting point of the POC (Proof Of Concept) to demonstrate how we can asserve a Meross smartplug with an Arduino MKR Wifi 1010.<br/>

Needs :<br/>
- Have the Meross smartplug IP.
- If we don't have the Meross smartplug IP, have a way to find it.
- Send a query to the plug to switch ON and OFF the plug.

For external user interface, we've added a push button.<br/>
When user used this push button, the Arduino MKR Wifi 1010 send a switch command to the plug to be ON or OFF.<br/>

For more information, see SCS.ino header.

----------------------------------------------------
# Header
The file begin with an header that describes the context of this programm<br/>
Everything placed between `/**************************************************************************\` and `\**************************************************************************/` are comment of the header<br/>
It talk about :<br/>
- The Autor
- The Hardware
- The needed files
- Their dependences
- The description of the goal of this POC
- The prerequisites

# Global declarations
## External libraries
First lines of code are dedicated to call external libraries with the `include` keyword.<br/><br/>
`SPI.h` and `WiFiNINA.h` are used together and able us to communicate through WiFi.<br/>
It's used to open a connection to the plug and then send the HTTP query.<br/>
<br/>
`WifiInterrupt.h` is the external library that i've made to package the management of sending the query to a Meross smartplug.<br/>
It able us to easy connect to the plug giving it's IP address and then, send a command (ON or OFF) to the plug. <br/><br/>
`WifiTools.h` provide an easy way to connect to a Wifi hotspot and also can easilly check if connection still up and relaunch it if not.<br/>
This library also provide some easy call to print local network information on serial port (like MAC Address, IP address, network informations as netmask etc...) .<br/><br/>
`SoftUnbouncedButton.h` is an implementation of managing the electrical bounced that produce a push button.<br/>
This managing is based on detecting electrical up front when the button is pushed and wait till a timer has gone to return the changed state.<br/>  
Waiting a few millisecond allow to let pass the bounce and then read a proper value.<br/>

## Global variables declarations
After the `include`s we have all global tools that we'll need to use and reuse.<br/>
- Wifi and network connection
- Button and state of this button management
- Meross' smartplug informations
- Application's modes used by the application itself or by user if we'd like to change the comportment of the software.
- Globals variables used to synthetise in one place some values as "Are we in debug mode and like to print lot of information on serial port?", "How many time do we wait to try again to find the Meross'smartplug?" and "Do the app wait a user to connect to the serial port on beginning?"

### Wifi and network connection
![wifi](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/codeWifiHeader.png)<br/>
Here you have to put your Wifi "name" in the `SSID` variable.<br/>
_Let your SSID between " symbol as : `#define SECRET_SSID "My Box Wifi Name"`_<br/>
And the same way, put your Wifi network password in the `SECRET_PASS` variable.<br/>

We can see below the 2 lines of Wifi authentication, 2 others lines that declare 2 objects used to communicate through Wifi.<br/>
- The `WifiClient` called `myClient` needed to connect to the plug.
- The `WifiTools` called `wTools` needed to connect to the Wifi and print some network informations.

### Push button management
![button](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/codeButtonHeader.png)<br/>
Here it's the declaration of the push button tools.<br/>
On the 1st line, we define the pin on which the push button is connected (pin number 20 as A5 in this example).<br/>
On the 2nd line, we declare the initial state that we supposed the plug is (false = OFF and true = ON).<br/>
On the 3rd line, we instanciate the object that represent the push button.<br/>   
This object will allow us to retrieve the state of the push button and launch a switch on the plug if the user push the button.<br/>
This initialisation is started giving 3 parameters :
- `BUTTON_PIN`, that is the number of the pin on which is connected the push button
- `onOff`, is the previously declared variable that contains the initial state of the plug
- `20`, that is the number of millisecond that we wait to avoid the push button bounces
 
### Meross plug management
![Meross](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/codeMerossHeader.png)<br/>
In this part, we declare needed information as :
- List of "sniffed" informations needed to communicate with Meross'smartplug (more informations on [How to sniff Meross's frames wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki/Retrieving-Meross'-plug-frame-from-an-Ubuntu-OS))
- `portMSS210` to contains the port on which we connect to the Meross'smartplug
- `serverMSS210` to contains the IP address of the Meross'smartplug
- `merossPlug` that is the object that represent the Meross'smartplug on the network and allow us to communicate with