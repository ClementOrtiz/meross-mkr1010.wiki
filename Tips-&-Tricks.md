Here we'll find some "Questions and Anwsers" about various subjects.

## Kicad
### Libraries
I have had a problem importing Regis's PCB projet on KiCad.<br/>
Schematics was correctly imported, but KiCad print a large error message when i wanted to see the association between schematics component and its footprint.<br/>
In fact, i've tryed so many thing that I think that I have corrupt a configuration file : `fp-lib-table`<br/>
This file lists all needed libraries for the current projet.<br/>
Placed in `~/kicad` path it will appear in "Global import" in FootPrint libraries management.<br/>
Placed in "project folder" path it will appear in "Local import" in FootPrint libraries management.<br/>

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
- The complexity of having different clearance made me create a lot of mass plan and it was graphically unreadable!

So went an other idea.<br/>
On component themself, you can parametrised clearance around the total footprint or just around a simple pad.<br/>
So I've created a footprint that is just a simple pad.<br/>
Placing this pad in the center of each holes, I was able to set a specific clearance around each holes



## Arduino & Development
### Arduino-cli
- How to make it accessible from anywhere in cli
- Some script to build and upload easily

### Using Atom
- Plugin's

### Arduino MKR Wifi 1010 doesn't have EEPROM
see FlashStorage lib

### e-rupteur : Does Tasmota fit all our needs?
- EsayESP, NodeMCU and others?