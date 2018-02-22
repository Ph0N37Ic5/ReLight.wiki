An executor can be defined as a programmatic link between physical inputs and outputs and logical objects for light control. In the way it is to be implemented it is not inconceivable to also allow virtual inputs, or other triggers.

## Physical types

### Buttons
A button might seem like the simplest of inputs, and it might well be in terms of physical implementation, but logically it can be expanded to do quite a number of things. Physically we are talking about an impulse switch, it can give either a high or low input after a little bit of debouncing.

Logically it can be represented as high and low static values, as well as rising and falling flanks in the changing from low to high values and vice versa. It can further be treated to act as either a momentary or a toggle switch by keeping a bit of state information. The flanks can be used for timing, either by measuring the time between the rising and falling flanks or by measuring the time between two consecutive flanks of the same type. It is also a possibility to measure the difference between high and low time within a given time interval to generate a value in a PWM manner.

Within the context of an executor all this again translates to a plethora of uses. The simplest being a flash button turning something on or off while the button is held down, possibly with the extension of an envelope. This would probably be best implemented using the flanks, in that a flash function would be turned on by the rising flank and then back off by the falling flank, as such it would be easy to extend the functionality to toggling by requiring the flanks to be equal, or that they should have one more of each flank before turning off.

The flanks might also be used to trigger macro functions or other functions associated with the logical object an executor is bound to, this would be as simple as receive flank->do action, but I do believe the flank should be configurable, you could even allow separate functions to be executed on the up and down flanks.

Timing would be implemented in much the same way as other functions, you could have a sync function on either or both flanks, allowing either a tap sync as two consecutive rising flanks, or a release sync as two consecutive falling flanks, or a quick setting by pressing on one beat and releasing on the next.

### Faders
A fader is a physical input that gives a value within a range when queried, although there exists variants that will give a value outside the range when no current input is given, for example touch faders with no touch input. As touch faders have no physical knob position, extra handling would have to be implemented for such faders.

As faders give a discreet value directly, it might be counter intuitive to have timing and envelopes affect parameters controlled directly by the given value. There may however be good thing to have timing and/or envelopes on related parameters not directly affected.

If the fader is controlling the intensity of a moving light, it might be prudent to snap in gobos, while moving the light into position over time, maybe even letting the colour follow a cross fade controlled by the fader. An executor then; should have ways of implementing all these possibilities with fair ease, through the interface.

### Encoders/Wheels
Encoders and wheels are the same thing with the exception of mounting direction. Encoders are usually sticking out of a surface, allowing one to grip most of the surface of and rotate about an axis normal to the surface. Wheels are usually allowing you to access a portion of the side and have an axis parallel to the plain in which it is mounted. Functionally they are the same, they both give off events of being rotated in one of two directions by a relative amount and can be mapped onto a range.

As these normally control a single parameter applying timing or envelopes to them would not be intuitive, but in the context of an executor they may control the values of faders and in these cases the rules of the fader should apply.

### Axis
Axis is a special case that is not often implemented in lighting consoles, but could be viewed as advantageous. An axis refers to a normally self returning fader, such as the varying directions of a joystick. It has a normal value, usually regarded as null, and an absolute value either positive or negative that is usually representing a continuous motion in the given direction. The normal construction of such devices lends itself well to controlling the pan and tilt motion of moving lights, especially those with unlimited rotation. An axis could very well be regarded as an encoder in all ways, and should act the same way.

### Indicators
Physical items such as LED's or other lights, simple displays and physical feedback devices should all expose state properties that can be read and written to in order to use the indicators for the various aspects of the controller. Virtual indicators on more advanced displays should also follow this, and should be possible to link to physical outputs.

## Filtering

### Timing
Some aspects of an executor might accept timing and should contain a local definition of this timing within the executor, although it may be linked to the logical object controlled by the executor, such as the cue timings of singular cues or the current cue of a sequence. Controls should also be implemented for linking the timings to a common timeout control.

### Envelopes
Envelopes describes the implementation of signalling in terms of adding a timing aspect to high and low values. A common implementation of this is the Attack, Decay, Sustain, Release envelope commonly found on instruments. This might be a good base envelope, maybe with the addition of a pre-release rise time, so that when for example a button is released, a spike is inserted before the value is finally released.

### Forms
A one shot waveform as would normally control an effect should be available to use as envelopes for both the ingress and the egress of parameters, either as the full waveform, or as a segment defined by in point and out point.

## Mapping

### Events
Physical inputs are providing interrupts or events when something changes such as the rising and falling flanks of a button press, the relative movement of an encoder, or the changing of a fader value. All these should be available logically to trigger functions within the executor or its related logical objects.

### States
States as the engaged or disengaged immediate or stored state of a button, the current value of a fader, or the state of indicators, should be available through query functions within the system. Some mechanics need also be implemented for the changing of these values, with some system of access control. You cannot change if a button is physically pressed, without removing physically what holds that button down, so such values should be read only. Some states might also be blocked by priority.

### Functions
The functions is the actual mapping between the physical input and the executor and related logic object controlled. It may be as simple as a `Go` trigger, advancing a sequence one step, or a more advanced call to a function block or node network.