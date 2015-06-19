## Lost Model Finder Hack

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

Here's a close-up of the bottom side (the top side with nothing but the through-hole buzzer is not interesting).

![Lost model finder PCB close-up](http://i352.photobucket.com/albums/r341/ladipro/IMG_7979.jpg)