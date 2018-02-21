# Observed DMX parameters

### Straight
Parameters with a mathematically functional relation to output, such as intensity values going from 0 to 255 for an 8 bit parameter, 0 being dark and 255 being as bright as the fixture can shine.

*This should be the default working mode for any parameter without defined ranges.*

These parameters lend themselves nicely to cross fades and mastering, as it is easy to create a smooth fade from one value to another.

### Split range
Parameters that has different functions at different values. Commonly the rotation speed of gobos, prisms and lenses. There is for example indexed rotation on the values 0 through 127 then counter clockwise rotation going from fast at 128 to slow at 190, a short stop area from 191 to 193, then clockwise rotation going from slow at 194 to fast at 255.

Something that has been observed but to a rarer degree, is combined intensity and strobe channels. Whereas the values from 0 to say 200 constitutes intensity and the values from 200 to 255 constitutes strobing at full intensity.

Both these cases creates complexity in terms of cross fading and mastering. There is of course seldom mastering on rotation, but cross fades is not uncommon.

The best option for the first case here would be if the fixture itself kept track of its rotational index a it rotated and could spin down to land on a proper indexed value by itself, but this is not commonly the case. From a controller viewpoint the best practise would probably be to send values to spin down to the slower speed or full stop if possible, and then swap to indexed rotation in a moment of darkness, to move in black.

For the second option things are a bit more tricky, the intensity part of the parameter would lend itself well to mastering, whereas the strobing part would not, and as such it is counter intuitive to master the whole parameter. Should the strobing go to the slower strobe speed before coming to a non strobed range and begin to lower intensity? Should it snap directly to a dimmed value and follow the master down? Maybe it should keep its value until blackout where it snaps to black? In that all of this might be acceptable solutions in various circumstances, there should probably be an easy way to configure this in both cues and masters, as well as in the parameters as a default mode.

### Modal parameters
Parameters have been observed to be modal, that is they are influenced by other parameters. Either by changing the way they operate or by being ignored all together.

A common thing to operate in this way is rotation channels being influenced by gobo selection. The gobo selection parameter will enable selecting the same gobo in different ranges and the gobo rotation will act as either indexed or continuous rotation in either direction accordingly.

Another not uncommon thing is colour selection values overriding colour mixing values. It has been observed red, green, and blue values being overridden by a colour temperature value, and all four parameters further being overridden by a colour selection value. It is also not inconceivable that some fixture would do this in a latest takes precedence way, making it difficult for a controller to fully know what colour a fixture has, unless it can be certain that it is the only controller.

There is a third observed modal system where a parameter being set to a certain value either continuously or for a given duration changes the mode of the entire fixture, such as the pixel mapping mode of the Clay Paky B-Eye series fixtures, or the control channel of some Stairville fixtures.

In the first two cases parameters should be handled as groups by the controller, and the group should store information about the modes relevant. In the third case a single parameter makes substantial changes to the entire fixture and as such it might be a better solution to present the controller with a different layout or set of parameters, in essence replacing the whole or parts of the fixture. In cases where the parameter changing the mode is temporary, there should also be a way to tell the controller if a different layout is more relevant than the current one.

### Flag parameters
Some parameters exist only to turn a single mode on or off, using a full octet to send a binary value, and with the newer consoles it would be conceivable to gather more such parameters in a single octet, saving data space in the protocol. A not uncommon way to do this is to have on and off ranges within a parameter, making guesswork for the controller to figure out what modes are actually active.

Another way to do this, which I haven't observed in lighting, but is not inconceivable, is to use the single bits of parameters to turn on or off modes, allowing 8 modes to be controlled with an octet, and taking the guesswork out. If the controller sends a high value in a bit the mode is on, a low value and the mode is off.

### Macro parameters
Some parameters will change a fixture mode by being on for a certain amount of time, others require a series of values to be present for given amounts of time to change mode. And some of these requires other parameters to be set to certain ranges to function.

It might be wise for a controller not to present these as straight values, but as macros that can be executed in a per fixture manner. In some cases, such as lamp on, where the fixture draws more energy for a short while, it might also be prudent to execute the macros sequentially, or with a delay per fixture.