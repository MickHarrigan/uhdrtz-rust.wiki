## Introduction
This will be an in-depth instructional manual for getting the High- Definition Real Time Zoetrope system up and running.

### Where to start

Set up the still piece of artwork on the wall and make sure it's securly placed.
You want to set up the camera in front of the still piece of artwork and secure the camera on the tripod and place the Arduino in a secure place. 


### Starting The Program

Once you have a physical components of the system set up, you will want to power on the Mini PC. There will be two sign in options. As a user, you will want to click on the UHDRTZ profile. Once logged in you will want to start the UHDRTZ application. You can do this by either pressing the Windows key on your keyboard or by moving the cursor to the upper left hand corner of the screen. Once you have done this, the UHDRTZ application should appear on the left side of the screen. Double click the application to start it. Once you have opened the application, you will see the following startup screen. 

![alt text](https://github.com/clostoski/uhdrtz-images/blob/main/Startup_screen.png?raw=true)

There are six sections total to the startup screen.

![alt text](https://github.com/clostoski/uhdrtz-images/blob/main/startup_options.png?raw=true)

1. Camera
    - This dropdown menu allows users to select from the avaliable connected cameras.
2. Quality
    - This dropdown menu allows users to select their desired screen resolution and frame rate.
    - i.e. 1080p at 60 FPS
3. Crank
    - This section shows whether the crank box arduino is connected to the Mini PC through bluetooth or not.
    - When it is not connected there will be a spinning loading symbol
    - If the arduino fails to connect automatically check that the arduino if powered on. If it is powered on and not connecting, press the small button on the arduino once to reset it.
3. Audio
    - This dropdown allows you to select from all loaded audio files. The UHDRTZ comes with one pre-loaded audio file.
    - If users wish to add a different audio file, press the **Open Audio Location** button to the right of the audio section.
4. Slices
    - This text box allows users to input the number of *slices* the displayed piece of art has. This will help determin the rotation speed and framerate of the program.
5. Continue
    - Once all settings are set to the users satisfaction, press the continue button to launch the full application
    - **Note:** The Continue button will not be pressable until the crank arduino is connected through bluetooth.

## Using the program

![alt text](https://github.com/clostoski/uhdrtz-images/blob/main/Application%20screen.png?raw=true)

At this point, the screen will be displaying a circular view of the camera's input. To open up the setting, press **SPACE**. This will open up the user interface as well as show the crosshairs. The user can utilize the crosshairs to line up the camera perfectly with the art so that the center of rotation of the art is the same as the cameras. Upon opening the settings, the user will also have access to several sub menus. 

1. Effects
    - The effects menu will allow the user to change the in camera settings. The settings are as follows:
        - Brightness
        - Contrast
        - Saturation
        - Camma
        - White Balance

![alt text](https://github.com/clostoski/uhdrtz-images/blob/main/Effects.png?raw=true)

2. Volume
    - This will allow the user to adjust the volume of the audio withing the program.

![alt text](https://github.com/clostoski/uhdrtz-images/blob/main/volume.png?raw=true)

3. Presets
    - This menu allows the user to select from several preset location options
        - Re-Center
            - This will place the image back into its default configuration
        - Semi-Circle
            - This will place the image so that only the top half is visible
        - Right
            - This will place the image on the right half of the screen and only display one quarter of the image
        - Left
            - This will place the image on the left half of the screen and only display one quarter of the timage
    - **Note:** The user can change the location and size of the image at any time by useing the arrow keys (for position) and useing PageUp/PageDown (for size)

![alt text](https://github.com/clostoski/uhdrtz-images/blob/main/presets.png?raw=true)

4. Rotational Speed Threshold
    - This sets the speed that the crank will need to be spun in order for the zoetrope image to reach max speed (Speed at which animation happens).

![alt text](https://github.com/clostoski/uhdrtz-images/blob/main/speed.png?raw=true)