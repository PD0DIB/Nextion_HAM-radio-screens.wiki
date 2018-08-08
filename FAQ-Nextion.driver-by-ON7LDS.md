### **NEXTION DRIVER by ON7LDS**

To be more flexible programming your Nextion for the MMDVMHost / Pi-Star setup, OM Lieven (ON7LDS) wrote a Nextion Driver.

It is **mandatory** for my **Model 7 Extended-Edition** screens; I did not implement all possibilities (yet, work in progress), thought with the written procedure 'how to install' this driver you have all possibilities as are on this page.

**REMARK: this driver works only if you connect your Nextion screen via an USB-to_TTL adaptor or GPIO pins of the Raspberry. It wil not work if you connect the Nextion via the modem/duplex board!**

**The following text is written by ON7LDS** (at the end of this text, there is a "how-to-install" part):

_The purpose of this program is to provide additional control for Nextion display layouts other than the MMDVMHost supplied layouts. It does this by sitting between MMDVMHost and the Nextion Display. This program takes the commands, sent by MMDVMHost and translates, changes, adds or removes these commands._

_The program will have to read MMDVM.ini to know the Layout, so it can set the baudrate accordingly._

_The program can take some commandline parameters, but it also is possible to set the configuration parameters in the MMDVM configuration file by adding an extra section [NextionDriver]._

_The NextionDriver program will change the commands as needed and adds extra info (i.e. temperature, TG's info, ...) and sends this to the Nextion display._

_This program also checks the network interface regularly, and it will show the most recent IP address, so you can check if the IP address changed._

_When the files 'groups.txt' and 'stripped.csv' are present, user and talkgroup names will be looked up and sent to the display._

  _* NOTE1 : both files have to be sorted in ascending ID order !_

  _* NOTE2 : for the user data lookup to work, you MUST switch off the DMRID lookup of MMDVMHost (check README-examples in the Nextion subdirectory)_

_The program also has the ability of receiving commands from the Nextion display. This way, one can provide buttons on a layout and do something in the host when such a button is pressed. One could, for example, make a 'system' page on the Nextion with system info and buttons to restart MMDVMHost, reboot or poweroff the host, ..._

_Yes, it is possible (when NextionDriver is running) to start/stop/restart MMDVMHost with buttons on the Nextion display !_

### **HOW TO INSTALL THE NEXTION DRIVER**

Before you can make use of the **Model 7-Extended Edition Screens**, you have to install this driver on the same SDCard as your MMDVMHost / Pi-Star is. This is how to do exactly that (via Pi-Star):

Goto the Expert Page => SSH Editor and login to your Raspberry (default=):

**User**: pi-star / **password**: raspberry)

Then on the command line, execute the next lines:
  * rpi-rw
  * cd /tmp
  * sudo wget http://on7lds.net/files/nextion-driver.tgz
  * sudo service mmdvmhost stop
  * sudo tar -xvzf nextion-driver.tgz -C /
  * sudo ./NextionDriver_ConvertConfig /etc/mmdvmhost     _(Do not forget the . at the beginning of this line!)_
  * sudo service mmdvmhost restart
  * exit

Best is to reboot your hotspot... finished.

After install the Nextion Driver, check (and correct if needed) in Pi-Star (or your build of MMDVMHost) the next settings.

Set in the Config Page the **Port** of the Nextion screen to **/dev/ttyNextionDriver** (if using a USB-to-TTL adapter) or **/dev/ttyAMA0** (if connected to the GPIO-pins at the Raspberry) and **ScreenLayout** to ON7LDS L3**

You will notice that in the MMDVMHost beyond the Nextion part of that page, there are some additions regarding this Nextion Interface:

Goto the Expert Page => MMDVMHost Editor (or mmdvmhost.ini file) to the Nextion part
  * check/set in the **Nextion** part, the driver at **/dev/ttyNextionDriver** (USB adapter) or **/dev/ttyAMA0** (connected to GPIO-RPi)
  * check/set in the **NextionDriver** part
    + Port: **/dev/ttyUSB0** (for **USB adapter**) or **/dev/ttyAMA0** (connected to the **GPIO pins** of RPi)****
    + LogLevel: 2
    + DataFilesPath: /usr/local/etc
    + GroupsFile: groups.txt
    + DMRidFile: stripped.csv

Reboot your hotspot.

Now you are ready to use the Model 7 Extended Edition screen layouts

73 de PD0DIB




