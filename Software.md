# Top Level Breakdown

## Foundation
The entire UHDRTZ is built on the [Bevy Game Engine](https://bevyengine.org/) with version 0.10.0. This is what defines the whole paradigm used.

The codebase consists of the following structure:
<TODO: tree diagram here>

At the top of this is the `src/` directory where all the actual source code is stored.

Next is the `assets/` directory, where the crosshair, test background image, and `audio/` directory are stored.

`audio/` is where the program checks for audio files to be played during runtime.
Audio must be in the `<filename>.mp3` format to be played.

## Plugins
Within this system there is a compartmentalization of functionality. This breakdown is between the Plugins of 