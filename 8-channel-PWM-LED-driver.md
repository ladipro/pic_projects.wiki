### Problem definition

This is more of a fun project. I challenged myself to drive 8 LEDs with a 12F629, each LED having one of 8 brightness levels, independent on each other. The idea was to program arbitrary LED animations, light pulses, "cylon" lights, etc. to spice up my night flyer. In addition to the 8-LED output, the device should also have an input to turn the animations on and off or cycle through them.

### Hardware

Hardware is pretty straightforward. Out of the 6 GPIO pins on the PIC, one (GP3) is input-only so we have a total of 5 output pins to drive the LEDs. 8 LEDs and 5 outputs, that calls for some kind of multiplexing. 74259 is a latch/demultiplexer, basically an 8-bit memory with parallel read and serial write. The Clr pin is not used, the rest of the lines (A0-A2, D, E) are connected directly to the PIC. The PIC can toggle individual LEDs by presenting the LED address on A0-A2 and the LED state on D. Then it pulls E down to latch the value.

[![LED driver schematics](http://i352.photobucket.com/albums/r341/ladipro/PIC_LED_driver.png)](http://i352.photobucket.com/albums/r341/ladipro/PIC_LED_driver.png)

My construction is a bit of a routing fail. LEDs and the SMD resistors have been desoldered from a cheap 12 V LED strip.

[![LED driver construction](http://i352.photobucket.com/albums/r341/ladipro/IMG_8505.jpg)](http://i352.photobucket.com/albums/r341/ladipro/IMG_8505.jpg)

### Software

The software side of things turned out to be more tricky. There are many constraints and the internal 4 MHz clock is just about enough to pull this off. Obviously, the PWM timing is critical here and I wanted it to run asynchronously with respect to the main light-effect logic to make the main loop simpler. The highest timer interrupt frequency that can be achieved with the internal clock is on TMR0 with 1:1 pre-scaler. The timer overflows every 256 ticks, which comes down to 3906.25 Hz interrupt rate. I was shooting for 8 brightness levels, from 0 (LED off) to 7 (LED on), and for a flicker-free PWM the on-off frequency should be at least about 50 Hz. The approximate LED on/off times for different brightness levels would then be:

 0) n/a - constantly off  
 1) 0 on, 1 off  
 2) 0 on, 2 off  
 3) 0 on, 4 off  
 4) 0 on, 8 off  
 5) 0 on, 16 off  
 6) 0 on, 32 off  
 7) n/a - constantly on  

For 6 to be one step dimmer than 7, the entire cycle length should be about 64, resulting in 3906.25 / 64 = 61 Hz PWM frequency with 0-100% duty cycle. This would work. Except that it's not quite possible to toggle 8 LEDs within one timer interrupt. That just won't fit in the 256 instruction cycles available. One LED is fine, two is pushing it.

What if we could work out a plan where within one interrupt at most one LED is toggled? This is indeed possible and the design I ended up implementing. A small C# program runs as part of the pre-build step to figure out this plan and generate a header file which is included in the PIC build. The header defines data EEPROM contents using the `__EEPROM_DATA` macro. At run-time, the timer interrupt routine keeps track of its position in the cycle and uses it as an index into the EEPROM data, one byte per cycle position. Based on the information read from EEPROM and the desired brightness of each LED, the interrupt routine decides what to do. It may 1) turn off one LED, 2) turn on one LED, 3) do nothing. The cycle length is 88 which is the smallest practical number where a non-overlapping toggle plan was found. LED on/off times have been slightly modified, these are the numbers for the first LED, other LEDs are simply offset by certain amount in the cycle:

 0) n/a - constantly off  
 1) 0 on, 1 off  
 2) 0 on, 4 off  
 3) 0 on, 8 off  
 4) 0 on, 15 off  
 5) 0 on, 23 off  
 6) 0 on, 45 off  
 7) n/a - constantly on  

PWM frequency is 3906.25 / 88 = 44.4 Hz, still satisfactory. Light effects are controlled with an R/C grade PWM signal (not to be confused with the LED PWM) of 1 to 2 millisecond duty cycle. Since we can't afford interrupt-on-change for the input PWM pin, which would mess up the LED timing, we simply poll the pin. It is precise enough for a simple on/off. All writes to the 8 bytes in RAM that hold the desired LED brightness are gated by a routine that  waits for the "right" moment in the cycle where such a change is safe. Otherwise there would be glitches. For example, if the first LED is at brightness 5 (i.e. scheduled to turn off at position 23) and the new desired intensity is 4, making this change at position 20 would mean that the LED would stay on until position 15 of the **next** cycle. Bad.

### Demo
In this video the program cycles through the three effects currently implemented in the main loop.

[![IMAGE ALT TEXT HERE](http://i352.photobucket.com/albums/r341/ladipro/PWMLEDDriver_video.png)](https://youtu.be/cPveAlK6dzg)