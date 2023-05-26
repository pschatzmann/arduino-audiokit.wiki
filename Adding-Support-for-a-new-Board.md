Before creating the definition of a new board (with a new board number), you should consider to use one of the generic boards as a starting point and just change your custom pins in the configuration. Further [details can be found here](https://github.com/pschatzmann/arduino-audiokit/wiki/GPIO-Overview-by-Selected-Board)

To define a __new board__ follow these steps:
1) Get a new free board number for the [AudioKitSettings.h](https://github.com/pschatzmann/arduino-audiokit/blob/main/src/AudioKitSettings.h) and update the Readme.md
2) Create a new pin configuration file in [/src/audio_board](https://github.com/pschatzmann/arduino-audiokit/tree/main/src/audio_board). I suggest that you copy an existing file and then just do your changes. 
5) Add the new logic in [src/audio_hal/audiokit_board_select.h](https://github.com/pschatzmann/arduino-audiokit/blob/main/src/audio_hal/audiokit_board_select.h)