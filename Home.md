### Programmer
First things first. This is the programmer I'm using for PIC12F629. It's a variation on the JDM style circuit, very minimalist. Components are not critical, just use common sense (or Ohm's law, whichever you prefer). The obvious downside is that it requires a COM port, something that new computers are typically not equipped with. If your motherboard has a serial port header, get that piece of flat cable with a DB-9 connector on it, sold under names similar to "PCI slot serial header" on eBay. If you don't have a computer with serial port, just get one on Craigslist. It's cheaper than messing with adapters, expansion cards and such. Note that this circuit needs high RS-232 voltage levels to be able to program the micro, so USB-to-TTL-serial adapters will not work.

[![Programmer schematics](http://i352.photobucket.com/albums/r341/ladipro/PIC_programmer.png)](http://i352.photobucket.com/albums/r341/ladipro/PIC_programmer.png)

The idea is simple. Programming clock and data is connected to RTS (connector pin 7) and DTR (pin 4), respectively. Data is also read via CTS (pin 8). The chip has one data line which alternates between low and high impedance mode, and we just use resistors to make this work. To enter programming mode, the PIC needs to see high voltage on its Vpp pin before Vdd is raised. Power comes from TXD (connector pin 3) and the delay is achieved by charging the capacitor. The zener clamps Vdd to ~5V.

A few pictures of the physical construction. I got these prototype boards for cheap from [here](http://www.hobbyking.com/hobbyking/store/__39440__DIY_PCB_Bread_Board_42x25mm_4pcs_bag_USA_warehouse_.html).

[![Programmer with cable and connector](http://i352.photobucket.com/albums/r341/ladipro/IMG_8023.jpg)](http://i352.photobucket.com/albums/r341/ladipro/IMG_8023.jpg)

Yay for the creative use of Cat 5e UTP! :) I have both a DIP-8 socket and a SOIC-8 daughter board adapter there for maximum compatibility.

[![Programmer close-up](http://i352.photobucket.com/albums/r341/ladipro/IMG_8031.jpg)](http://i352.photobucket.com/albums/r341/ladipro/IMG_8031.jpg)

As for software, I have a great experience with [IC-Prog](http://www.ic-prog.com/).

[![IC-Prog screenshot](http://i352.photobucket.com/albums/r341/ladipro/IC-Prog.png)](http://i352.photobucket.com/albums/r341/ladipro/IC-Prog.png)
