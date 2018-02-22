A parameter is a collection of descriptors defining the handling of one or more channels of physical output in DMX or a parameter of a fixture in ACN.

For DMX this would entail one to three offsets into the address range of the fixture defining 8, 16 or 24 bits of data controlling the same aspect of the fixture. In ACN this would reference part of the DDL, and as such care should be taken to be compatible to this.

Some of the simplest parameters would be just this reference to the physical attribute of the fixtures. Other more complex functionalities of fixtures would require more advanced control metrics. This is where ranges, values, macros and transitions come in.

## Values
A value is a specific defined value that can be sent to a fixture to give one specific result. There are several sub-classes of values.

### NamedValue
A value with a related logical name, for ease of use by humans.

### BinaryValue
A NamedValue that specifies a bit that can be set and unset within a parameter.

### ColorValue
A NamedValue with a colour representation. This might be a wavelength or a set of wavelengths that this colour will add to, subtract from or replace the fixtures output colour with.

### ImageValue
A NamedValue with an image representation. Preferably a vector image, but raster images should also be accepted.

### MacroValue
A NamedValue with an associated time for which it will be held to have an effect on the fixture.

## Ranges
Ranges define a limited set of numbers that preform a single function within a fixture. Ranges may also have an ingress point, allowing smooth fades between ranges.

### NamedRange
A range with an associated name, for ease of reference for human readers.

### MacroRange
A special NamedRange case where the specified values are played in order for their given duration.

### ModalRange
A NamedRange that is only valid if one or more other parameters have values within specified ranges.

### ModalMacroRange
A MacroRange that is only available if a set of given parameters are within given ranges.

### WheelRange
A NamedRange that snaps to whole values given. Typically gobo selections or colour wheels.

### ModalWheelRange
A WheelRange only available if a set of parameters are within valid ranges.

## Macros
As you can see from the above, macros are implemented through special variations of ranges and values.

## Transitions
When transitioning from one range to another within a parameter a straight value cross fade is often not a good way to do things. For example going from an indexed gobo rotation would then include going first to the end of the indexed range, then going through an entire range of spinning the wrong way fast to slow before going from slow to fast in spinning the right direction. In this case it would be better to snap to the stop value just before the spinning in the right direction, then cross fading from there to the right spin value.

This is what transitions are about, defining relations between the various ranges telling how to do cross fades for jumps in one direction. So for a parameter with three ranges there would typically be six transitions defined to tell how to do every possible cross fade between the possible combinations of ranges.