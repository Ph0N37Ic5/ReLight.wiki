# Abstractions
In order to make a controller easier to use; a number of abstractions should be in place.

### Presets
The ability to separate out values for parameters and store them as presets have been proven crucial in programming, especially for show that plays in multiple venues. The ability to update a small number of positions for example, rather than a long cue list where these positions repeat.

### Venue
Having travelled a good deal between venues, I have noticed that shows tend to get cluttered with various fixtures loaded into the show. Adding a layer of abstraction here I would think would make things easier.

Say the show contains virtual fixtures with given parameters, and there is a separate venue definition that you can link in to the show. Each virtual fixture would be linked to a physical venue fixture, and you could link as an example virtual gobos, to those present in the current physical fixtures.

Keeping the venue as a separate file would allow this file to be shared with people programming later shows, so they could do a lot of the programming before arrival. A link to common fixtures could be kept with the show, so less of the setup would have to be done for each venue. This would also make it easier to track and clean out some of the clutter that builds up in a touring show.

The venue fixtures would no longer need separate fixture numbers, and cloning, but would simply be controlled through the virtual fixture stored within the show. Thus any changes would also be updated in the show, not just for the cloned fixtures.

### Cue
Presets already exists as a roundabout way of doing this, but say you could store a cue separately from cue lists, and link to it from the list rather than making a copy. I know this is done in ChamSys consoles, but they store all cues like this, and it generates a fair bit of clutter. I would like most cues to live just within their assigned sequences, but for some cues that repeats often such as black outs it could be useful to have a common updatable cue for these.

### Sequence list
Allowing a master list of sequences that calls sequence lists would be useful. You could configure various transitions, such as leaving the previous list on until the first cue of the next list has loaded, or you could make sure the previous list has completely faded out before fading in the next one, giving a through black effect. You could implement executor page changes into this list keeping this out of the individual sequence.

A feature that might also be implemented with this is the ability to execute two parallel sequences, and enable/disable them separately. Say you have a show that in some venues has a follow spot operator, but not all. You could have a sequence containing extra front lighting that you enabled when the follow spot where absent, that ran in parallel with your main sequence.

### Executor
Rather than assigning sequences/cue lists, cues, chases, effects, parameters or anything else that might accept physical input, directly to physical inputs; executors are created to handle the connection between the physical buttons, faders and wheels and the logical objects.

An single physical input is defined as an executor, and multiple executors can be linked together to control multiple aspects of a logical object. Even the same aspect of a logical object can be controlled by multiple inputs through linking. You may for example have a physical fader on several fader layers, control the size of an effect.

There should also be a possibility for several executors to refer to the same logical object without being linked. You could have executors referring to a sequence as a sequence and two chases of varying rate and cross fade times.