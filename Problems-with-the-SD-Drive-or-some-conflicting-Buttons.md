## SD / SDFAT Library
The working of the SD drive depends on the dip switches. Please check the documentation of your board. Usually the setting OFF, ON, ON, OFF, OFF is recommended.  

Please note that an active SD drive might also deactivate some of the buttons because the same GPIOs are used.

You can also switch off the automatic SD initialization:
- At compile time: (e.g. in the AudioKitSettings.h) by defining AUDIOKIT_SETUP_SD to 0 if you do not intent to use the SD card. 
- At runtime: by setting the sd_active to false in the AudioKitConfig that is passed to the begin method.
Example:
```
  auto cfg = kit.defaultConfig();
  cfg.bits_per_sample = 16;
  cfg.channels = 1;
  cfg.sample_rate = 8000;
  cfg.sd_active = false;
  kit.begin(cfg);
```
## SDMMC Library

All DIP Switches must be in the on position

## Formatting

If you have any issues with the formatting I suggest to use the [official SD Formatter](https://www.sdcard.org/downloads/formatter/)