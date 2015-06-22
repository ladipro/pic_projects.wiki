### Problem definition

This is more of a fun project. I challenged myself to drive 8 LEDs with a 12F629, each LED having one of 8 brightness levels, independent on each other. The idea was to program arbitrary LED animations, light pulses, "cylon" lights, etc. to spice up my night flyer. In addition to the 8-LED output, the device should also have an input to turn the animations on and off or cycle through them.

### Hardware

Hardware is pretty straightforward. Out of the 6 GPIO pins on the PIC, one (GP3) is input-only so we have a total of 5 output pins to drive the LEDs. 8 LEDs and 5 outputs, that calls for a demultiplexer. 74259 is a latch/demultiplexer, basically an 8-bit memory with parallel read and serial write. The Clr pin is not used, the rest of the lines (A0-A2, D, E) are connected directly to the PIC. The PIC can toggle individual LEDs by presenting the LED address on A0-A2 and the LED state on D. Then it pulls E down to latch the value.

[![LED driver schematics](http://i352.photobucket.com/albums/r341/ladipro/PIC_LED_driver.png)](http://i352.photobucket.com/albums/r341/ladipro/PIC_LED_driver.png)