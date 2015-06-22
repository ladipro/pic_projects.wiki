### Problem definition

This is more of a fun project. I challenged myself to drive 8 LEDs with a 12F629, each LED having one of 8 brightness levels, independent on each other. The idea was to program arbitrary LED animations, light pulses, "cylon" lights, etc. to spice up my night flyer. In addition to the 8-LED output, the device should also have an input to turn the animations on and off or cycle through them.

### Hardware

Hardware is pretty straightforward. Out of the 6 GPIO pins on the PIC, one (GP3) is input-only so we have a total of 5 output pins to drive the LEDs. 8 LEDs and 5 outputs, that calls for a demultiplexer. 74259 is a latch/demultiplexer, basically an 8-bit memory with parallel read and serial write. The Clr pin is not used, the rest of the lines (A0-A2, D, E) are connected directly to the PIC. The PIC can toggle individual LEDs by presenting the LED address on A0-A2 and the LED state on D. Then it pulls E down to latch the value.

[![LED driver schematics](http://i352.photobucket.com/albums/r341/ladipro/PIC_LED_driver.png)](http://i352.photobucket.com/albums/r341/ladipro/PIC_LED_driver.png)

### Software

The software side of things turned out to be more of a challenge. There are many constraints and the internal 4 MHz clock is just about enough to pull this off. Obviously, the PWM timing is critical here and I wanted it to run asynchronously to the main light-effect logic to make coding effects easier. The highest timer interrupt frequency that can be achieved with the internal clock is on TMR0 with 1:1 pre-scaler. The timer overflows every 256 ticks, which comes down to 3906.25 Hz interrupt rate. I was shooting for 8 brightness levels, from 0 (LED off) to 7 (LED on), and for a flicker-free PWM the the on-off frequency should be at least about 50 Hz. The approximate LED on/off times for different brightness levels would be:

 0) n/a - constantly off  
 1) 0 on, 1 off  
 2) 0 on, 2 off  
 3) 0 on, 4 off  
 4) 0 on, 8 off  
 5) 0 on, 16 off  
 6) 0 on, 32 off  
 7) n/a - constantly on  

For 6. to be one step dimmer than 7, the entire cycle length should be about 64, resulting in 3906.25 / 64 = 61 Hz. This would work. Except that it's not quite possible to turn on 8 LEDs within one timer interrupt. That just won't fit in the 256 instruction cycles available.