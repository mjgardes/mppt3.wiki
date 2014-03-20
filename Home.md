Project overview:
The circuit design is based on a Weinberg topology, which is sort of like a push-pull switching power supply with a flyback transformer.  This was selected because it appears to have a response that will allow reasonably efficient solar power conversion during bright midday sunlight and also during twilight hours until Vin dips below Vo/2.

Hack^wDesign process:
After failing once with a basic buck converter brain-dumped onto a whiteboard and yet again with a full-bridge topology ripped from some application notes, I did some reading and settled on the Weinberg circuit.  

A Beaglebone Black was selected for the controller for convenience and cheapness.  Features that would be nice to have would be automatic tuning of power supply parameters, data logging, remote control and monitoring and other fun stuff.  These are low priorities.  

I'm currently struggling with getting the PWM subsystems under control on the am335x to generate the switching waveforms.  All 6 of the chip's PWM outputs seem ideally suited to this application, however the drivers in the Linux kernel are not.  The main control that is missing is the phase offset between A and B outputs.  Frequency modulation would be nice to have but is not absolutely necessary.  I'm currently looking at using the PRU as a bridge between userspace and PWM controls because it doesn't require rebuilding the kernel (ugh). 

[Information I have found to be helpful](https://github.com/mjgardes/mppt3/wiki/References-and-Notes)