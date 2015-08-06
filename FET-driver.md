### Problem definition

The ability to turn on/off a high current load, that's it.

### Hardware

Nothing to see here, really. R1 limits the current flowing to and from the gate on transition, which may be substantial in bigger transistors. R2 prevents the gate from "flapping in the breeze", especially important if the PIC is socketed and potentially not present in the circuit. C2 is an attempt to smooth out the output voltage in case some kind of PWM control is attempted. My Q1 is FDD8880 (Fairchild Semiconductor, 30V, 58A) but almost any N-channel would likely do.

[![FET driver schematics](http://i352.photobucket.com/albums/r341/ladipro/PIC_FET_driver.png)](http://i352.photobucket.com/albums/r341/ladipro/PIC_FET_driver.png)

### Software

Straightforward! The biggest realization here was that TMR1 must be stopped before reading its value. Otherwise the read value may end up wrong.
https://github.com/ladipro/pic_projects/issues/1