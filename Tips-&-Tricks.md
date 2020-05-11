Here we'll find some "Questions and Anwsers" about various subjects.

## Kicad
### Libraries
I have had a problem importing Regis's PCB projet on KiCad.<br/>
Schematics was correctly imported, but KiCad print a large error message when i wanted to see the association between schematics component and its footprint.<br/>
In fact, i've tryed so many thing that I think that I have corrupt a configuration file : `fp-lib-table`<br/>
This file lists all needed libraries for the current projet and associate aliases.<br/>
Placed in `~/.config/kicad` path it will appear in "Global Libraries" in FootPrint libraries management.<br/>
![fpG](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/FootPrintLibrary.png)<br/>
_Figure 1 : Global footprint library_<br/><br/>
Placed in "project folder" path it will appear in "Project Specific Libraries" in FootPrint libraries management.<br/>
![fps](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/FootPrintLibrarySpecific.png)<br/>
_Figure 2 : Specific footprint library_

Mine was corrupted (I think i've tryed to download it on Internet and retrieve a none compliante file),<br/>
**The simpliest solution to solve it, was to retrieve Regis'one that was on his computer.**<br/>


### Custom Clearance around holes
In SCS project board it was asked that spacer that will be fixed through the 7 fixation holes, mustn't touch the mass plan.<br/>
As this, it was needed to enlarge clearance auround this holes.<br/>
I've tryed a first tricks:<br/>
Clearance can be parametrised when you create a mass plan.<br/>
So i've made several mass plan with there own clearance.<br/>
-> It works, but have some inconvenients :
- The circle around holes was sometimes "home made" so wasn't really a "circle".
- The complexity of having different clearance made me create a lot of mass plan and it was graphically unreadable!<br/>
![Unr](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/massPlanUnreadable.png)<br/>
_Figure 3 : Unreadable mass plan_

So went an other idea.<br/>
On component themself, you can parametrised clearance around the total footprint or just around a simple pad.<br/>
So I've created a footprint that is just a simple pad.<br/>
Placing this pad in the center of each holes, I was able to set a specific clearance around each holes.<br/>
![rea](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/massPlanReadable.png)<br/>
_Figure 4 : Readable mass plan via "special footprint"_

To do it, rigth click on the added footprint, then "Edit" :<br/>
![clea](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/CustomClearance.png)<br/>
_Figure 5 : Custom clearance_



## Arduino & Development
### Arduino-cli
![ard](https://hackster.imgix.net/uploads/attachments/1098631/_KO62pz7JJb.blob?auto=compress%2Cformat&w=900&h=675&fit=min)
Arduino-cli is a commandline programm that allows you to compile and upload your sketches to you Arduino's board.<br/>
It's a convenient way when you want to use an other IDE that the Arduino IDE.<br/>

To install it, I let you follow the "readme" in the [official repository](https://github.com/arduino/arduino-cli).<br/>
After following this guide, you'll have the arduino-cli installed but need to call full path arduino-cli each time you want to use it. So we'll make a trick that allow us to call it as a global program without writing each time the full path.<br/>

You need to edit `~/.bashrc` file.<br/>
Scroll down and you'll find an `alias` part.<br/>
At this place, you'll add the following line :<br/>
`alias arduino-cli="pathToTheApplication"` and of course replace "pathToTheApplication" with the path of your arduino-cli installation.<br/>
Save and close your edit.<br/>

We have created an alias, but this file is only loaded on Ubuntu login... so it won't be effective after saved it up.<br/>
To made the alias work rigth now, we need to say to Ubuntu to reload the file. To do it, launch this command line :<br/>
`source ~/.bashrc`

Now the new alias is loaded and you can execute Arduino-cli simply by writing `arduino-cli` (without full path) in your terminal.<br/>

Ok now we have an easy access to Arduino-cli... but compiling a sketch require a loooong command-line that is not really intuitive.<br/>
In my personnal used, I've made 2 bash scripts that launch arduino-cli command :
- One to simply compile as i can see if there some syntaxics errors.
- An other to compile and upload.

As this, when I'm coding, I've just to launch thoses scripts to ensure that everythings is ok.<br/>

Also I found a little bug in arduino-cli...<br/>
When we launch a compile, it generate files with the name of the .ino file... full name with extension.<br/>
But when we launch the upload command... it search for a file named like the .ino file, but **without** the extension..!<br/>
So between compile and upload... we need to remove the ".ino" that is writen in the generated files.<br/>

This script of compile and upload, launch the compile, then remove the ".ino" and launch the upload :
> #!/bin/bash<br/>
#$1 => folder & filename<br/><br/>
filenameext=$(basename -- "$1")<br/>
directory=$(dirname "$1")<br/>
filename="${filenameext%.*}"<br/><br/>
cd $directory<br/>
~/git/arduino-cli/bin/arduino-cli compile --fqbn arduino:samd:mkrwifi1010 $filenameext<br/><br/>
mv $filenameext.arduino.samd.mkrwifi1010.bin $filename.arduino.samd.mkrwifi1010.bin<br/>
mv $filenameext.arduino.samd.mkrwifi1010.elf $filename.arduino.samd.mkrwifi1010.elf<br/>
cd ..<br/>
~/git/arduino-cli/bin/arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:samd:mkrwifi1010 $filename<br/>

To launch this script in a terminal, you'll call it like this : `sh ./scriptName.sh fullPathOfInoFile`
where :
- `scriptName` is the name of the script that you have created.
- `fullPathOfInoFile` is the path to the .ino file that you need to compile and upload.

And.... as we see how to create aliases... you may want to create an alias for quickly access to this scripts with an alias !

### Using Atom
![atom](http://www.developpez.com/public/images/news/atom-IDE0.png)
After searching for a light and efficient IDE, I've found `Atom`.<br/>
It allow syntax coloration, auto-completions and so on.<br/>

Also a good point on this "IDE" was that it allow a full customisation by installing plugins.

With thoses plugins, you can install one that allows you to create internal command... and create a "compile" and "upload" command. Then with an other plugin... create a custom toolbar to have a quick access to thoses commands.

I've tryed it but don't succeed... An internal error occured each time I called the command... to be continued...!

### Arduino MKR Wifi 1010 doesn't have EEPROM
SCS project need to store information like SSID and SECRET_PASSWORD of the Wifi network but also the IP address of the smart plug.
As MKR 1010 doesn't have EEPROM, current SCS.ino file store localy thoses informations.<br/>
But it's not a good solution because you need to have the source code to modify it, then compile and upload each time you need to change your Wifi network or each time that smart plug change it's IP.

It seems that there's a Library that allow programm to store information directly to the flash memory.<br/>
=> Official repository of [FlashStorage Library](https://github.com/cmaglie/FlashStorage)

I haven't tested it yet, but it seems to work on MKR Wifi 1010.<br/>
Please read carefully readme explaination of the limitation and danger that introduce this library.<br/>


### e-rupteur : Does Tasmota fit all our needs?
Today, Regis like to change the smart plug for a Sonoff one.<br/>
This smart plug is on a ESP8266 cpu and allows to flash firmware to install an OpenSource one.<br/>
In [prospecting Wifi smart plug wiki](https://github.com/ClementOrtiz/meross-mkr1010/wiki/Prospecting-on-Wifi-Smart-Plug) I propose the Sonoff plug and explain what a Youtube tutorial suggests to do.<br/>

The main goal is to modify an existing firmware to add some features attached to SCS project. (as getting an order on iterative length of warm and manage the ON and OFF as standalone)

So I've donwloaded Tasmota firmware sources and have a quick look.<br/>
On first view, It seems that ... it's quite little complicated to find a place where we can introduce custom code...

So that why this opened question : Does Tasmota fit all our needs?<br/>
Today, there's some other firmware that are maybe more simple to customise?<br/>

Here a a non-exhaustive list of firmware that I've found/heard :
- [ESPEasy](https://github.com/letscontrolit/ESPEasy)
- [NodeMCU](https://www.nodemcu.com/index_en.html)
- [Espressif - ESP8266_AT](https://github.com/espressif/ESP8266_AT)