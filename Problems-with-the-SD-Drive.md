The working of the SD drive depends on the dip switches. Please check the documentation of your board. Usually all switches must be set to on or off!

You can also switch off the automatic SD initialization (e.g. in the AudioKitSettings.h) by defining AUDIOKIT_SETUP_SD to 0 if you do not intent to use the SD card. 

Please note that an active SD drive might also deactivate some of the buttons because the same GPIOs are used.