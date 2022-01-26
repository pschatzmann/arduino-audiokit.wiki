1. Create a new PlatformIO Arduino Project for the ESP32
2. Update platformio.ini

```
; PlatformIO Project Configuration File for arduino-audiokit-hal
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
lib_deps = https://github.com/pschatzmann/arduino-audiokit-hal
lib_ldf_mode = deep+
build_flags = -DCORE_DEBUG_LEVEL=5 -DAUDIOKIT_BOARD=5 
monitor_speed = 115200
```
3. Create you sketch
4. Compile

The full list of the supported boards and settings can be found in [AudioKitSettings.h](https://github.com/pschatzmann/arduino-audiokit/blob/main/src/AudioKitSettings.h)