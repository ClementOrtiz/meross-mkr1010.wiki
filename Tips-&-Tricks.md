Here we'll find some "Questions and Anwsers" about various subjects.

## Kicad
### Libraries
I have had a problem importing Regis's PCB projet on KiCad.<br/>
Schematics was correctly imported, but KiCad print a large error message when i wanted to see the association between schematics component and its footprint.<br/>
In fact, i've tryed so many thing that I think that I have corrupt a configuration file : `fp-lib-table`<br/>
This file lists all needed libraries for the current projet and associate aliases.<br/>
Placed in `~/.config/kicad` path it will appear in "Global Libraries" in FootPrint libraries management.<br/>
![fpG](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/FootPrintLibrary.png)<br/>
Placed in "project folder" path it will appear in "Project Specific Libraries" in FootPrint libraries management.<br/>
![fps](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/FootPrintLibrarySpecific.png)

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
![Unr](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/massPlanUnreadable.png)

So went an other idea.<br/>
On component themself, you can parametrised clearance around the total footprint or just around a simple pad.<br/>
So I've created a footprint that is just a simple pad.<br/>
Placing this pad in the center of each holes, I was able to set a specific clearance around each holes.<br/>
![rea](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/massPlanReadable.png)<br/>

To do it, rigth click on the added footprint, then "Edit" :<br/>
![clea](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/CustomClearance.png)



## Arduino & Development
### Arduino-cli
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

As this, when I'm coding, I've just to launch thoses scripts to ensure that everythings is ok.

Compile and upload script :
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

And.... as we see how to create aliases... you may want to create an alias for quickly access to this scripts with an alias !

### Using Atom
After searching for a light and efficient IDE, I've found `Atom`.<br/>
It allow syntax coloration, auto-completions and so on.<br/>

Also a good point on this "IDE" was that it allow a full customisation by installing plugins.

With thoses plugins, you can install one that allows you to create internal command... and create a "compile" and "upload" command. Then with an other plugin... create a custom toolbar to have a quick access to thoses command.

I've tryed it but don't succed... An internal error occured each time I called the command... to be continued...!

### Arduino MKR Wifi 1010 doesn't have EEPROM
see FlashStorage lib

### e-rupteur : Does Tasmota fit all our needs?
- EsayESP, NodeMCU and others?