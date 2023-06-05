### Server and Client
The instrument is built on 2 parts:
1. **the client** is responsible for having an **instrument screen**. When the player plays a sound, it will produce a sound for themselves locally, while sending an `InstrumentPacket`s to the server - passing in their `NoteSound` object.
2. **The server** is responsible for handling said `InstrumentPackets`s. It will play all the stuff as described by the `NoteSound` object to each individual client within a range of 16 blocks by sending them a `PlayNotePacket`.  
It is done like so because each client can request to play a different type instance of a note's sound, as described in the instrument's *"Instrument Audio Channel Type"* setting.



### Resources
All resources for any instrument's screen should be kept under `assets\<modid>\textures\gui\instrument\<instrument>`.
Although it is not required, I'd generally recommend it. Not only do I use it, but the instrument screen is basically a GUI element - So, just keep it sorted under that folder.

## Our Goal

We're going to start simple, and assume that all you have in mind is a simple instrument that inherits the 21 notes style - per se, **a piano**.

<sub>_*Quick sidenote, I'd actually love to implement a piano into this mod but I just don't have the sounds for it. If you actually make it that'd be very epic and I'll be in a life's debt to you._</sub>