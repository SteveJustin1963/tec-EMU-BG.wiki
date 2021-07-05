Welcome to the tec-EMU-BG wiki!

## Test journal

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
we will https://github.com/SteveJustin1963/tec-EMU-BG
the usb part needs to load a driver

![](https://github.com/SteveJustin1963/tec-EMU-BG/blob/master/pics/load-drive.png)

- load driver for emu then transfer ECHO file..pass
- reove rom and place EMU board into socket
- the "eprom socket is 0000-07FF, 
- RAM is 800-0FFF, 
- expansion socket is 1000-17FF, 


- you still need RAM, EMU only emulates eprom, 
- if EMU is in eprom socket, it will place your code from 0000, when you code in the assembler, you'll usually want to tell it where your code is originating. Default to MON1B/2 ROMS internally, and with reset line to EMU, after code loads it'll restart and load the new ROM image" (BG)
- reboot, load echo, run putty 9600, shows nothing 
- "It should print out "Echo 2020", not convinced the ACIA is working yet. use logic probe/oscilloscope, should see bits on the line. code does the right thing in emulator-simplified scenario. could write simpler program just wrote output some characters. too many variables. guess 6850 is good." (JH) 
- I press reset on the TEC-1, nothing ? hung code ? "It should do nothing. It doesn't have a monitor. We can add code to display stuff but the idea is to be really simple. One possible issue is the RAM_SIZE was set too big. Unless you changed it, it was set to 64K - ROM_SIZE. It should have been much lower like 2K. This is an issue because the stack pointer is set to the end of RAM, i.e that would be a crash. Set it for a 2K ROM and 2K RAM. i.e.  
  * ROM_SIZE        equ     $800
  * RAM_SIZE        equ     $800      

* [I would have seen a problem if I had set the emulation file correctly to reflect 
the memory map of the TEC-1. For emulation in asm.80, the mycomputer.emu file should have the lines 
  * memory.rom.from 0x0000
  * memory.rom.to     0x7FF
  * memory.ram.from 0x800
  * memory.ram.to     0x1000

* [This may not solve the problem but it's one source of bugs. Also I created another file in the same folder. It does one thing: prints "Hello World!" over and over. simple.z80
  * left:   main.z80
  * right: hello.z80" 







 