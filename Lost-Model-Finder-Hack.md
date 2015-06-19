### Problem definition

I got a bunch of "lost model finder" devices from a friend. These can be bought for a very low price from overseas online stores, on eBay, etc. The device has two short pigtails with a male and female servo connectors. You plug the male in the receiver and optionally connect whatever was originally using this channel to the female part. You guess it, all three wires just pass-through. The device monitors the PWM signal and if it's not changing for some period of time, the onboard buzzer will start beeping at high volume.

![Lost model finder](http://blueskyrc.com/images/lost_model_buzzer.jpg)

I tried using the device as is but it soon became annoying enough that I decided to modify it. First, for some reason the device beeps a couple times right after power-on. Second, the delay is way to short, around 25 seconds in the copies I got. It usually takes me way longer than that to carry the model to the flight line, resulting in more unnecessary annoying beeping.

My requirements were:  
1. Couple of short beeps on power-on to signal that the device is operational.  
2. Beeping after ~15 seconds of no PWM. This is the "forgot to turn on the radio" case.  
3. Beeping after ~15 minutes of unchanged PWM. This is the "forgot to turn off the model" case.  
4. Beeping at any time by explicitly setting PWM to a certain value. This is the "crash / lost visual contact with the model" case.

### Device analysis

Here's a close-up of the bottom side (the top side with nothing but the through-hole buzzer is not interesting). Surely you will guess where those vias are going.

![Lost model finder PCB close-up](http://i352.photobucket.com/albums/r341/ladipro/IMG_7979.jpg)

There's a few things worth noting. Notice that the chip (unmarked by the way, probably an ASIC) gets its power through pin 1 which is not connected to the power lead directly but instead via the SMD LED. This is very likely a cheap way to step the voltage down to something safe from 6V or maybe even 7.4V. Since the chip sources current on pin 2 to drive the buzzer via the NPN transistor, the side-effect of this design is that the LED increases on intensity when the buzzer is beeping. Also worth noting is that the PWM input is connected directly to pin 4 and via R1 to pin 3 as well. I'm not sure why.

### Hack

Luckily the unknown chip is pin compatible with PIC12F629. Pin compatible here means simply power because (almost) everything else is programmable. Check out the [data sheet](http://ww1.microchip.com/downloads/en/devicedoc/41190c.pdf). We have a choice of getting the PWM input from GP3 or GP4, and drive the buzzer with GP5.

Software-wise, we set up interrupt-on-change on GP3. In the interrupt code, we measure PWM (the standard RC signals are positive, between 1 and 2 milliseconds long, and spaced somewhere between 10 and 30 milliseconds. 16-bit timer TMR1 with 1-microsecond resolution, i.e. no pre-scaler, is used for the measurement and all the business logic to figure out if and how we should be beeping is implemented in the ISR. Because the buzzer does not oscillate by itself, it needs to be actively driven at approximately 2.7 kHz to achieve maximum loudness. This means that we have a competing time-critical activity. Using a timer interrupt wouldn't fly here because both the IOC and timer interrupt need to be fairly precise, otherwise we would be losing PWM precision and/or introducing sound artifacts. The solution here is to simply do the beeping in the main loop, disable interrupts, and ignore the first falling edge on GP3 after re-enabling interrupts. The obvious downside is that we can't be beeping constantly, there have to be gaps to catch at least one full input pulse.