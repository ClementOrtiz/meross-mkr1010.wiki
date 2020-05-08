As needed by A3C Presqu'île association,
We'll see here how to retrieve Meross' plug frame from an Ubuntu OS.

**Quick overview** :
In this chapter, we'll see how to use the "Man in the middle" (MITM) technic to listen what the cell phone's Meross app send to the plug to start or stop the plug.

**Prerequisite** : 
- The Meross app is installed on your phone.
- The plug is fully installed on your private network.
- Your phone is connected on the same Wifi as the plug.
- Your computer is connected on the same network as plug (Wifi or Ethernet).

**3 steps needed** :
- Define what's the plug IP.
- Launch a MITM attack
- Record frames

__________________________________________________________________________________
_________________________________________
### Define what's the plug IP
#### **Firstly** we'll need to know our network parameters.
On a terminal, launch an `ifconfig`.<br/>
![ifconfig command](https://i.ibb.co/c8QZd7d/ifconfig.png)<br/>
_Figure 1 : ifconfig_

We can read this informations as this :
- Chapters : Here we see 2 chapters : One titled **enp0s3** and an other titled **lo**, this is what we call the "Interface name"
- Lan Informations : `inet`, `netmask`, `broadcast`, so on...

`inet` is your IP address on this Interface/Network.<br/>
`netmask` is a representation of the range of IP allowed on this Interface/Network.<br/>
`broadcast` is the IP of the "controller" of the Interface/Network.


_In this example, I don't have Wifi connection, but only ethernet and loopback interface._

if you are on ethernet, search for `enpsXsY` (where X and Y are number)
or search for `ethX` (where X is a number)
or .... something else than `wlanX` and `lo` 

On the second line of this chapter you'll see a `inet` and `mask` values.<br/>
**Note them, we'll need it in next step.**

_In this example, i've noticed `192.168.1.13` as IP and `255.255.255.0` as mask._

if you are on wifi, search for `wlanX` (where X is a number) chapter.

-----------------------------------
`ifconfig`'s cheat :<br/>
To find the right interface, keep in mind just the first letter of each chapter. <br/>
Then letter **'e'** is for **ethernet**<br/>
letter **'w'** is for **Wifi**<br/>
and letter **'l'** is for **loopback**<br/>

------------------------------------------------------------------------------------------------
#### **Sencondly**, we'll launch a command that scan the network to retrieve you Meross plug IP.

On terminal,
send the following nmap command (maybe needed to install nmap with a `sudo apt-get install nmap`)<br/>
`sudo nmap -sn 192.168.1.0/24 | grep "Meross"`

Where `192.168.1.0/24` decomposed as follow : 
- `192.168.1` is the base of my IP that we have retrieve in **First Step**, where i've added `.0`
- `/24`is the transcription of the mask (`255.255.255.0` that we have retrieve in **First Step**) into CIDR. see [wiki](https://fr.wikipedia.org/wiki/Sous-r%C3%A9seau) for more explanation.
_Reminder : the mask represent the range of IP allowed in the network._

![nmapGrep](https://i.ibb.co/3RvrHXF/nmapGrep.png)<br/>
_Figure 2 : nmap with grep_<br/>
One line must appear, <br/>
if not, launch this same command without `grep` : `sudo nmap -sn 192.168.1.0/24`<br/>
![nmapSolo](https://i.ibb.co/7K55CF4/nmapSolo.png)<br/>
_Figure 3 : nmap without grep_<br/>
Then search for a line where "Meross" appears. In front of this line, you'll see the plug IP (in my example : 192.168.1.11)

_Note your plug's IP!_

----------------------------------------------
-----------------------------------------------
## Launch a MITM attack

![MITMAtck](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/man-in-the-middle-attack.png?raw=true)

### Quick overview of MITM (Man In The Middle) attack in our environment:<br/>
![prisepc](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/schemaPcPrise.png?raw=true)<br/>
_Figure 4 : connection schematics with computer_<br/>
> As we see in this figure, Meross plug is connected directly to the box. It's the `Original connection`<br/>
If a new computer enter in the network (called B), it'll connect directly too.<br/> 

> There is 2 ways that the Meross app connect to the plug<br/>
> * By the internet, this way, the message to switch ON or OFF the plug is encrypted and can't be read.<br/>
![TelInternet](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/SchemaTelInternet.png?raw=true)<br/>
_Figure 5 : connection schematics with cell phone_<br/>

> * By the local network, this way the message is sent directly to the plug and is not encrypted and can be read.<br/>
![TelLan](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/SchemaTelLan.png?raw=true)<br/>
_Figure 6 : connection schematics on network_<br/>

> Hint : `Broadcasted messages `are messages that are send to everyone on the network. They're frequently used when a computer enter in a network as "Hello everyone, I'm new to this network and i'd like an ip address?! Who is the DHCP server please?!"<br/>
An other service is used in this way **called ARP**. It means this message "Hello everyone! Juste remember that my physical addresse (MAC) is XX:XX:XX:XX and I'm at IP : XXX.XXX.XXX.XXX/ If someone what to talk to me... I feel alone..."<br/>
This is this message that we'll use to hack the box and the Meross' plug.<br/>

### What's going on during MITM attack?<br/>
**The computer** will **send ARP** query to **Meross' plug**, tailling that **he is the box**. As this, when plug search for box's IP, it's the computer's IP that will be retrieve.<br/>
And so on with the Box, as this when box will search to respond to the plug, it's the computer's IP that will be retrieve.<br/>
![ARP](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/MitmAttack.png?raw=true)<br/>
_Figure 7 : ARP schematics_<br/>

Chronologically, when the Meross' app on phone send a switch command to the plug :
- Frame goes to box
- The box search for Meross' plug IP : Computer's one is given
- Computer does an action (recording frame) and relay this frame to the real Plug's IP
- Plug compute incoming data and build it's response
- The Plug search for the Box's IP : Computer's one is given
- Computer does an action (recording frame) and relay this frame to the real Box's IP
- Box relay to Meross' app

_In this schema, the response is not visible to keep it more readable._<br/>
![mitm](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/SchemaMitm.png?raw=true) <br/>
_Figure 8 : Man In The Middle schematics_<br/>

--------------------------------------
### How to do this?
To do so, we'll need an other app that it's called `Ettercap`<br/>
`sudo apt-get install ettercap-graphical`

Then launch this app with your habitual app launcher.<br/>
![search for applications](https://zupimages.net/up/20/11/a9c4.png)

and then search for search for `ettercap`<br/>
![search](https://zupimages.net/up/20/11/g6dp.png)


![Unified sniffing](https://zupimages.net/up/20/14/fzwf.png)<br/>
Select Sniff and Unified sniffing.



![Select Interface network](https://www.securitynewspaper.com/snews-up/2018/12/02-3-1024x576.png)<br/>
Select your network interface. Maybe it's not `eth0`. It's like `enpXsX` for ethernet or `wlanX` for wifi.



![Scan for hosts](https://www.securitynewspaper.com/snews-up/2018/12/04-3.png)<br/>
Select the Scan for hosts option



![Host list](https://www.securitynewspaper.com/snews-up/2018/12/02-4.png)<br/>
Showing the host list



![Select Target](https://www.securitynewspaper.com/snews-up/2018/12/05-3-1024x576.png)<br/>
Select the line where the plug IP appears.
And don't forget to click `Add to Target 1`



![Launch Attack](https://www.securitynewspaper.com/snews-up/2018/12/05-4.png)<br/>
![Launch](https://www.securitynewspaper.com/snews-up/2018/12/06-3-1024x576.png)<br/>
Launch attack

> At this point, **computer A** "thinks" that **Box** is at the IP of the **computer B**<br/>
And **Box** "thinks" that **computer A** is at IP of the **computer B**

## Record frames
We'll use tcpdump that maybe need to be installed too `sudo apt-get install tcpdump`<br/>

In a first time, I propose to make a dry run without recording to be sure that we catch frames.<br/>
In a new terminal, run `sudo tcpdump -nn -A -s 0 dst XXX.XXX.XXX.XXX and port 80`<br/>
Where `XXX.XXX.XXX.XXX` is your Meross' plug IP.
![tdsf](https://i.ibb.co/BZPtTW6/tcp-Dump-Sans-Fichier.png)<br/>
_Figure 9 : tcpdump without writing in file_<br/>
Then hit `CTRL+C`to end the capture.


Once you launch this command, take your phone's Meross app, activate and desactivate your plug. You should see lines appearing on your terminal.

This time we'll record the frames by launching `sudo tcpdump -nn -A -s 0 -w yourFileName.pcap dst XXX.XXX.XXX.XXX and port 80`
![tcf](https://i.ibb.co/F01qvCF/tcp-Dump-Avec-Fichier.png)<br/>
_Figure 10 : tcpdump writing in file_<br/>

Now we have recorded frames in the given file, we can do frame inspection!

## Frames inspection
Search for your recorded file and open it with your favorite text editor.

Firstly, search for the word "messageId" (it's a keyword in Meross' message).
Your cursor will be positionned at the line that contains the text that we'd like to retrieve.<br/>
![search](https://zupimages.net/up/20/14/2uby.png)<br/>

Copy this line to a new fresh text file, you would have something like this : <br/>
(I've formatted it with an [online formatter](https://jsonformatter.curiousconcept.com/) to be more readable)<br/>
![frame](https://zupimages.net/up/20/14/bqd5.png)

Now we just have to copy this elements in Arduino sources.<br/>
Search for SCS project and open [SCS.ino](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/src/SCS/SCS.ino) file<br/>
Actually it's on lines 74 to 76.<br/>
![CodeLines](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/CodeLines.png?raw=true)<br/>

And we'll copy the data like this : <br/>
![copy](https://github.com/ClementOrtiz/meross-mkr1010/blob/master/docs/pictures/CopyingValues.png?raw=true)

## Sources : 

[https://www.securitynewspaper.com/2018/12/14/monitor-traffic-using-mitm-man-in-the-middle-attack/](https://www.securitynewspaper.com/2018/12/14/monitor-traffic-using-mitm-man-in-the-middle-attack/)