# AI Thinker AudioKit

The Audio Boards have different DIP Switches. On some boards the word ON is printed on the upper left corder of the switch. We will use the word ON, in our documentation if the switch is in the upper position showing away from you.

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

The ESP32 provides an example to test the SDMMC which is using the following pins:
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

### 1 Bit Mode

__The DIP Switches__ must be in the __N/A, OFF, ON, OFF, OFF__ position. This has the advantage that you can still use the KEY2 if you set the first Dip Switch to ON! The critical setting here is to activate CMD.

### 4 Bit Mode

__The DIP Switches__ must be in the __OFF, ON, ON, OFF, OFF__ position. The critical setting here is to activate CMD and DATA3.
 
### ESP32-S3
For the ESP32-S3 you need to define the pins:

```
   //1 bit mode
   setPins(ESP_SD_PIN_CLK, ESP_SD_PIN_CMD, ESP_SD_PIN_D0);
   //4 bit mode
   setPins(ESP_SD_PIN_CLK, ESP_SD_PIN_CMD, ESP_SD_PIN_D0, ESP_SD_PIN_D1, ESP_SD_PIN_D2, ESP_SD_PIN_D3);
```

Please note that ESP32 does not allow to change the pins and therefore will always fail.


## Formatting

If you have any issues with the formatting I suggest to use the [official SD Formatter](https://www.sdcard.org/downloads/formatter/)