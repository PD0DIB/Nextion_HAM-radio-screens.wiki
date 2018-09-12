## **NextionDriver for Modem connection**

**`[The first part IS A TEMPORARILY WORK ARROUND, should be changed in one or two weeks] `**

**[PART 1]**

Preferable start with a fresh Pi-Star image.
It's possible on the existing one, but if you've installed the NextionDriver already, you have to follow this procedure first (DO NOT TYPE ==> those marks are just to recognize that you have to enter that command or line):

Goto Configuration page:  ==> **Expert page** ==> **SSH**

Login with your credentials (default User= pi-star  password=raspberry)

Make read/write with:  ==> **rpi-rw**

change dir to /etc with:  ==> **cd ..**  again:  ==> **cd ..**, the go to ==> **cd etc** and remove the existing file mdvmhost.old with:  ==> **sudo rm mmdvmhost.old**

You have to **proceed** with a **new image or changed image** with the next part:

Goto SSH (again) and **cd ..** **cd..** (twice), the goto **cd /etc**
and add extra line in mmdvmhost:

==> **sudo nano mmdvmhost**

Goto the section Transparent Data, with looks like:

[Transparent Data]
* Enable=**1**
* RemoteAddress=**127.0.0.1**
* RemotePort=**40094**
* LocalPort=**40095**

and add this line at the end of that section:

==> **SendFrameType=1**

type:  ==> **[ctrl] O**  to save this where O is Oscar (letter).
type:  ==> **[ctrl] X**  to quit the editor


**[PART2]**

EXIT the terminal and start SSH again and login.

Then execute the following commands:

==> pi-star@pi-star(ro):~$ **rpi-rw**
 

then we go to the /tmp directory

==> pi-star@pi-star(rw):~$ **cd /tmp**
 

there we download the tgz with the necessery files in it.

==> pi-star@pi-star(rw):tmp$ **wget http://on7lds.net/files/nextion-driver.tgz**
 

stop mmdvmhost

==> pi-star@pi-star(rw):tmp$ **sudo service mmdvmhost stop**
 

extract the files

==> pi-star@pi-star(rw):tmp$ **sudo tar -xvzf nextion-driver.tgz -C /**
 

patch your MMDVMHost config file

==> pi-star@pi-star(rw):tmp$ **sudo ./NextionDriver_ConvertConfig /etc/mmdvmhost**
 

You'll see something like :

Processing ...
  Serial port for Nextion was /dev/ttyUSB0
  changing to /dev/ttyNextionDriver
  Inserting [NextionDriver] section

Inserted section :
------------------------------
[NextionDriver]
Port=/dev/ttyUSB0
LogLevel=2
DataFilesPath=/usr/local/etc/
GroupsFile=groups.txt
DMRidFile=stripped.csv

------------------------------
 

The Nextion port and the extra configuration section in the MMDVMHost config file were added.
You can review this when checking the config file in expert mode (http://pi-star.local/admin/expert/edit_mmdvmhost.php), you'll se there is an extra section 'NextionDriver' and a extra line in the Transparent section.

restart mmdvmhost

==> pi-star@pi-star(rw):tmp$ **sudo service mmdvmhost restart**
 
then exit from shell

==> pi-star@pi-star(rw):tmp$ **exit**

Now you have to configurate Pi-Star:

Go to the configuration page and set:

**[Transparent Data]**

Enable:		1

RemoteAddress:	127.0.0.1

RemotePort:	40094

LocalPort:	40095

SendFrameType:	1

**[Nextion]**

Port: 		/dev/ttyNextionDriver

Brightness: 	50

DisplayClock:	1

UTC;		0

ScreenLayout:	3

IdleBrightness;	20
 
**[NextionDriver]**

Port: 		modem

LogLevel: 	2

DataFilesPath:	/usr/local/etc/

GroupsFile:	groups.txt

DMRidFil:	stripped.csv

removeDim:	0

Execute (click) Apply Changes and repower the system.

Done !! (Don't forget to connect your screen to the modem: TX on RX and RX on TX)