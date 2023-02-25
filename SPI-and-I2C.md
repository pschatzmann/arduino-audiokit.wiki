It seems that most people are not familiar with their boards. 

# I2C

__I2C__ is used to __communicate with the audio chip__. We use Wire1: This allows you to use the Wire object in your code w/o impacting the AudioKit.

This can be changed - if needed - with the help of __AUDIOKIT_WIRE__ in AudioKitSettings.h. 
You can also decide to use the original ESP32 I2C API based implementation instead of the wire library.

If the I2C communication is failing it can have multiple reasons:

- different boards are using different I2C pins, so your pin mapping might be wrong
- You try to use the the AC101 driver on an ES8388 board (or vice versa)
 
so it is critical that you select the right board number

# SPI

SPI (using VSPI) is used by default to communicate with the SD Drive. This can be configured with the help of __AUDIOKIT_SD_SPI__ in AudioKitSettings.h. Please note that you don't need SPI if you access the drive via SDMMC. In this case you can deactivate it by setting AUDIOKIT_SETUP_SD 0.

Fortunately the SD related pins are the same across all boards!

Further information on how to use the SD drive can be found in the [next chapter](https://github.com/pschatzmann/arduino-audiokit/wiki/Problems-with-the-SD-Drive-or-some-conflicting-Buttons).
