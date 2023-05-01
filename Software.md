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

- Rust to write all of the code for animating the still image in 4K
- Rust to write 4K video and sending it to the Arduino
- Rust to make the display rotate the image of the artwork as the user pleases
- Rust to allow the audio to be outputted no matter the rotation of the crank on the Arduino
- Rust to provide the output resolution 
- Rust to provide the output frame rate
- Rust to write the GUI implementation
- Rust to work on different effects of the image
     - Saturation
     - Light balance
     - Gamma

- Markdown to write the User Guide