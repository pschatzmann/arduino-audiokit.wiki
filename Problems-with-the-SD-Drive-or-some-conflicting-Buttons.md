## SD / SDFAT Library
The working of the SD drive depends on the dip switches. Please check the documentation of your board. Usually the setting __OFF, ON, ON, OFF, OFF__ is recommended.  

Please note that an active SD drive might also deactivate some of the buttons because the same GPIOs are used.

You can also switch off the automatic SD initialization:
- At compile time: (e.g. in the AudioKitSettings.h) by defining AUDIOKIT_SETUP_SD to 0 if you do not intent to use the SD card. 
- At runtime: by setting the sd_active to false in the AudioKitConfig that is passed to the begin method.
Example:
```C++
  auto cfg = kit.defaultConfig();
  cfg.bits_per_sample = 16;
  cfg.channels = 1;
  cfg.sample_rate = 8000;
  cfg.sd_active = false;
  kit.begin(cfg);
```
In some exceptional cases you might want to use the SD of the AudioKit w/o setting up any AudioKitStream. In this case you have to initialize the SD SPI pins yourself:

```C++
// These pins are defined in the HAL
// #define PIN_AUDIO_KIT_SD_CARD_CS 13  
// #define PIN_AUDIO_KIT_SD_CARD_MISO 2
// #define PIN_AUDIO_KIT_SD_CARD_MOSI 15
// #define PIN_AUDIO_KIT_SD_CARD_CLK  14

void setup() {
    SPI.begin(PIN_AUDIO_KIT_SD_CARD_CLK, PIN_AUDIO_KIT_SD_CARD_MISO, PIN_AUDIO_KIT_SD_CARD_MOSI, PIN_AUDIO_KIT_SD_CARD_CS);
    ...
```



## SDMMC Library

__All DIP Switches__ must be in the __on__ position: SDMMC is using the following pins:
```
  SD Card | ESP32
     D2       12
     D3       13
     CMD      15
     VSS      GND
     VDD      3.3V
     CLK      14
     VSS      GND
     D0       2  (add 1K pull up after flashing)
     D1       4
 
```

The ESP32 provides an example to test the SDMMC...

## Formatting

If you have any issues with the formatting I suggest to use the [official SD Formatter](https://www.sdcard.org/downloads/formatter/)