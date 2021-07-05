 

* attempt to install
* "You'll need to install the driver, google your windows version and how to install an unsigned driver" (BG)
* "Why does Windows care whether a device driver is signed or unsigned? What is the difference?" 


"Unsigned drivers are considered potentially malicious. For the security and safety of your entire system,  Microsoft recommends only using signed drivers.  Windows will notify you if a driver is unsigned. Unsigned drivers do not have publisher verification or treaceability to a certification authority, and may have been changed since it was signed and released to the public."

https://www.totalphase.com/blog/2016/05/windows-care-whether-device-driver-signed-unsigned-difference/

* we know Ben, all good, proceed
* trying advice from https://www.raymond.cc/blog/loading-unsigned-drivers-in-windows-7-and-vista-64-bit-x64/view-all/
* try option 4
![](https://github.com/SteveJustin1963/tec-APUS/blob/master/pics/opt4.png)
* reboot
look at device manager, update driver of unknown device in usb list
![](https://github.com/SteveJustin1963/tec-EMU-BG/blob/master/pics/load-drive.png)

* load driver and transfer ur ".bin" file
* if placed emu into ram...wrong...needs to go in rom socket
* BG; 
  * eprom socket is 0000-07FF, 
  * RAM is 800-0FFF, 
  * expansion socket is 1000-17FF, 
* you need RAM, the eprom emulator only emulates the eprom, 
* if you fit the emulator in the eprom socket, it will place your code from 0000, 
* when you code in the assembler, you'll usually want to tell it where your code is originating, 


==================

## loading code
the usb part needs to load a driver

![](https://github.com/SteveJustin1963/tec-EMU-BG/blob/master/pics/load-drive.png)

- load driver for emu then transfer ECHO file..pass
- remove eprom chip and place EMU board into rom socket
- the "eprom socket is 0000-07FF, 
- RAM is 800-0FFF, 
- expansion socket is 1000-17FF, 
- you still need RAM, EMU only emulates eprom, 
- if EMU is in eprom socket, it will place your code from 0000, when you code in the assembler, you'll usually want to tell it where your code is originating. Default to MON1B/2 ROMS internally, and with reset line to EMU, after code loads it'll restart and load the new ROM image" (BG)

 






 