# Goal
This page is about the study of how to communicate with the Arduino serial port and records all exchanged data in a file for a further analyze.

Searching on web does not help me to find the rigth application that allows to read data, send data and record data to a file...

So the retain solution is to build an application that give us thoses functionnalities.

_____________________________________________________
# Studying
## Used language
I think I'll prefer Java language for thoses bests reasons :
- It is cross plateform as you have a JVM ([Java Virtual Machine](https://fr.wikipedia.org/wiki/Machine_virtuelle_Java))
- It is a high level programming 
- Easy to find lib's that allow Serial Port communication
- I've got skill in this language!

## Listing needed functionnality
- Read incoming data from serial port
- Send data (for interactiv command) to the serial port
- Write read and sent datas to a file
- GUI to manage easyly thoses functionnalities


_____________________________________________________
# Prospecting
## GUI framework choice
I allready know the **Swing framework**.<br/>
It's an old but approved GUI framework that is fully functionnal on cross plateform side.<br/>
But it's made on MVC pattern and is a quite heavy solution for such a little program.

Also exists the **Java FX framework**.<br/>
I don't know this framework but it seems to me a little bit modern as Swing.<br/>
Based on what i've seen on a [tutorial](http://emmanuel.adam.free.fr/site/spip.php?article143), it seems more easy to develop with this framework.

## Serial port communication
My first research found **jSerialCommunication** library that can be found [here](https://github.com/Fazecast/jSerialComm).<br/>
It seems really well written, lot of contributors and tests prouve that this library is strong.
And has a Maven repository!

Then i found [RXTX library](https://blog.henrypoon.com/blog/2010/12/25/installing-rxtx-for-serial-communication-with-java/). I have already used this library in my older project and I remember that's this lib give me all functionnality (as read and write) I need.<br/>

Writing this post, it's a quit overview of available library and I know that we need to search deeply in positive and negative view of thoses libraries.

## Writing to a file
Also for a Java beginner, this functionnality isn't complicated.<br/>
Java main's framework allowed nativelly to write files. Also exists Apache libraries that give a high level developping this feature.<br/>


_____________________________________________________
# Designing
## GUI
![maquette](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/SerialJournalizer.png?raw=true)<br/>
The graphical user interface will need this inputs :
- Port and Baud rate to use to connect to the Arduino
- Field to write and send data to the Arduino
- Field to specify where do we write the journalation

## Engine
When application starts, it initialize with all allowed serial port.
- User select the rigth serial port and baud rate then launch a connection.<br/>
May be a message can be written in the text area if a problem occured when connecting
- The Arduino application initialise and may ask user in wich configuration it'll start.<br/>
At this point, user can write in text field to send it's commands.
- When configurating Arduino is ended, user may like to records incoming data. So he confirms the file path and then click on "Write" (or maybe "record" be more adapted?). At this point, I think that button may change it's color to ensure the user that application is recording. Also, application must write on the flow the data to file to avoid an error when user close to quickly the app.
- When finnished, user click to stop recording and can close the app. (may be add a "open" bouton to launch the recorded file in a text editor)
- At this time, it will be preferable to ask user if he really wants to close when a record is still running?