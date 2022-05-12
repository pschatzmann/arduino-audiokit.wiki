It seems that most people are not familiar with their boards. 

# I2C

I2C channel 1 is now used by default to communicate with the audio chip. This can be changed with the help of __AUDIOKIT_WIRE__ in AudioKitSettings.h



# SPI

SPI (using VSPI) is used by default to communicate with the SD Drive. This can be configured with the help of __AUDIOKIT_SD_SPI__ in AudioKitSettings.h. Please note that you don't need SPI if you access the drive via SDMMC. In this case you can deactivate it by setting __AUDIOKIT_USE_WIRE__ 0.