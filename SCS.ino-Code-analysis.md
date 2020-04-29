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

### Application mode
![AppMode](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/codeAppModeHeader.png)<br/>
This part talk about "Application Mode", what it is?<br/>
As the application maybe need to firstly search for Meross' IP address and then send query to this address.<br/>
I've decided to implement a "Mode" management. As this, the application can change it's mode when it has reach some point. Or maybe the developper itself can change the mode of the application to completly change the comportment of the application.
To do this, the variable `appMode` is declared to contains this mode.<br/>
This is where we define how the application start.<br/>
Does it start by searching the IP address of the plug? <br/>
Or does it start directly by sending query to the plug (assuming the retains plug IP is ok)? <br/>
Or does it start in a special mode to test some feature? <br/>

So in first part of this code, I've define several modes with the `define` keyword :
- `APPMODE_SEARCHING`, when the app search for plug's IP address
- `APPMODE_SENDING`, when the app allow user to send query to the plug
- `APPMODE_BTN_TEST`, when I wanted to test the `SoftUnbouncedButton`'s library (and also an example of how to completly change the app comportment!)
/!\ You can add other mode if you want but take care to assign an number that isn't used by an other mode !<br/>

In the second part of this code, we simply have the declaration of the `appMode` variable that is initiated by the mode that will be used on application startup.<br/>

### Global variables
![GlobVar](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/codeGlobalHeader.png)<br/>
Here I've declared variables that contains values that are used in many place (and avoid us to replace the value in many place when we'd like to change) or values that have a real impact in the application comportment.

- `isDebug` allow the app to print on serial port informations about what's going on the app (for example, it print the frame that will be send to the plug and print the plug's response)
- `waitingTime` is used to wait before trying again to find plug's IP address
- `waitForSerial` is used to ask the app to wait that an user connects to the serial port or not

----------------------------------------------------
# Main Algorithm
## Sequence Diagram
More informations about sequence diagram can be found on [Wikipedia](https://fr.wikipedia.org/wiki/Diagramme_de_s%C3%A9quence)<br/>
![SeqDiag](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/SequenceDiagram.png)<br/>
Diagram realise with [StarUML](http://staruml.io/)<br/>
You maybe can see it more clearly by clicking [here](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/SequenceDiagram.png)

Here we can have a quick view on the relations between each objects.<br/>
- Initialisation of all globals variables and hardcoded values (creation of WifiTools, WifiInterrupt and SoftUnbouncedPushButton objects)
- Starting Setup
- Initialisation of Push button pin
- Initialisation of Serial port
- Connection to Wifi as define by the globals variables while connection is not successful
- when Wifi connection is success, print Wifi network informations
- Starting Loop
- Reading `appMode` variable to switch the application mode
- if `Searching`, ask WifiTools to find the plug IP
- if `Sending`
- read push button state via SoftUnbouncedPushButton library
- if button pushed, send a query to the plug via WifiInterrupt library

## Activity Diagram
More informations about activity diagram can be found on [Wikipedia](https://fr.wikipedia.org/wiki/Diagramme_d%27activit%C3%A9)

![actDiag](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/ActivityDiagram.png)<br/>
Diagram realise with [StarUML](http://staruml.io/)<br/>

Here we have an other view on what's going on the application.<br/>