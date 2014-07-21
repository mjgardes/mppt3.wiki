I have not tested the switching circuit yet because I thought it would be cool to get the i2c bus lit up first.  The sensor that's directly connected works great!

I've been trying to create this circuit:

http://54.187.81.171/files/mjgardes-job_762.pdf

You'll find the software on the references page (see below) if you want to run it yourself. 

The waveforms around D1 and D2 appear fine, but the voltage across D3 never actually goes positive.  I'm beginning to wonder if my selection of the 14CBH3321R0K1 will even work as a flyback transformer.  

The circuit design is based on a Weinberg topology, which is sort of like a push-pull switching power supply with a flyback transformer.  This was selected because it appears to have a response that will allow reasonably efficient solar power conversion during bright midday sunlight and also during twilight hours until Vin dips below Vo/2.

After failing once with a basic buck converter brain-dumped onto a whiteboard and yet again with a full-bridge topology ripped from some application notes, I did some reading and settled on the Weinberg circuit.  

A Beaglebone Black was selected for the controller for convenience and cheapness.  Features that would be nice to have would be automatic tuning of power supply parameters, data logging, remote control and monitoring and other fun stuff.  These are low priorities.  

Right now I'm just utilizing the Bone's PRUs to generate the switching waveforms because the stock debian Linux kernel doesn't give me enough control over the PWM generation subsystems (though they'd be ideal for this task (hmm, maybe try one of those new RT kernels that are coming out?)).

One of the IV sensors is working fine now, which is exciting, but the signals are apparently not getting through the optocouplers to the sensor on the input stage.  I'm going to check the levels on the power input side to see if i need to adjust the pull-ups.  Deadline is fast approaching, so I should get this prototype going pretty soon and put an order in for good boards.  

<s>...If i can't get the sensor working on the input side, I could do the current/duty sweeps on the output current and pretend.  I might do that just to meet my July deadline.  It should give me a good enough approximation of MPPT.</s>

For now, I'm shorting the two grounds together and bypassing i2c bus isolation.  Still keeping the FETs isolated though because the gate drivers are working well.

The waveforms across Q1 and Q2 look like what i would expect from a flyback transformer.  It turns out that the peak voltage here may be several times the input voltage, so my FETs may not be able to tolerate the spikes in normal operation.  

<s>The only way i can think to proceed from here is to start mapping out the frequency/duty/Vin space and measure the output.  Yay, fun hours in the electronics lab this weekend.</s>

Well, two dead beaglebones after that adventure.  Time to buy some more and maybe start looking into cheaper dev boards.  Stellaris?  Tiva?

[Information I have found to be helpful](https://github.com/mjgardes/mppt3/wiki/References-and-Notes)