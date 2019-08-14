# LSynth Chip specifications

## Behavior:
The LSynth chip will have four channels. Each channel has a floating point number that loops from 0 to 1, representing the period of the sound playing. This number advances by frequency/timestep allowing generated waves to be contiguous over different pitches and waveforms.

When the volume is set to a new value the LSynth chip will interpolate the volumes over the course of a time specified by the chip. (2 milliseconds.) This is done to prevent pops caused by abrupt volume changes.

## Each channel can synthesize:
0 Sine<br>
1 Triangle<br>
2 Half-Rectified Sine<br>
3 Square<br>
4 Pulse<br>
5 Saw<br>
6 Noise<br>
7 Custom

## Functions:
**Enable**<br>
Turns on the chip, allowing it to initialize everything that it needs to before synthesizing.

**Change channel's frequency**<br>
Sets how many times per second the period on a specific channel is completed.

**Change channel's volume**<br>
Sets the volume of a channel. All samples synthesized by this channel will be multiplied by this number.

**Change channel's waveform**<br>
Sets the index of an algorithm the specified channel will use for synthesizing samples.

**Set channel's custom waveform**<br>
Sets the form of the specified channel's custom waveform. Format is a table of 16 values between -1 and 1.