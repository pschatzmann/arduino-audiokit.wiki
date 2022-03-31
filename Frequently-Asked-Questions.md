- Question: __Unfortunately, after compiling and flashing your code (i.e. player-sd-audiokit), I am getting the following error messages__
```
rst:0x1 (POWERON_RESET),boot:0x1f (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:1
load:0x3fff0030,len:1184
load:0x40078000,len:12804
ho 0 tail 12 room 4
load:0x40080400,len:3032
entry 0x400805e4
[D] AudioKit.h : 173 - audio_tools::AudioKitStreamConfig audio_tools::AudioKitStream::defaultConfig(audio_tools::RxTxMode)
[D] AudioKit.h : 181 - void audio_tools::AudioKitStream::begin(audio_tools::AudioKitStreamConfig)
[I] I2SConfig.h : 78 - rx/tx mode: TX
[I] I2SConfig.h : 79 - port_no: 0
[I] I2SConfig.h : 80 - is_master: Master
[I] I2SConfig.h : 81 - sample rate: 44100
[I] I2SConfig.h : 82 - bits per sample: 16
[I] I2SConfig.h : 83 - number of channels: 2
[I] I2SConfig.h : 84 - i2s_format: I2S_STD_FORMAT
[I] I2SConfig.h : 92 - pin_bck: 14
[I] I2SConfig.h : 93 - pin_ws: 15
[I] I2SConfig.h : 94 - pin_data: 0
[D] AudioKit.h : 31 - AudioKitConfig audio_tools::AudioKitStreamConfig::toAudioKitConfig()
[D] AudioKit.h : 127 - -> AUDIO_HAL_CODEC_MODE_DECODE
[D] AudioKit.h : 94 - audio_hal_iface_format_t audio_tools::AudioKitStreamConfig::toFormat()
[D] AudioKit.h : 109 - -> 0
[D] AudioKit.h : 67 - audio_hal_iface_samples_t audio_tools::AudioKitStreamConfig::toSampleRate()
[D] AudioKit.h : 78 - -> 44100
[D] AudioKit.h : 50 - audio_hal_iface_bits_t audio_tools::AudioKitStreamConfig::toBits()
[D] AudioKit.h : 57 - -> 16
[W] AudioKit.h : 43 - sd_active = true
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   ->Wire.endTransmission: 2
Error:   codec init failed!
Error:   audio_hal_init
[E] AudioKit.h : 185 - begin faild: please verify your AUDIOKIT_BOARD setting: 5
```
    -> Answer: As the error message indicates you have selected __the wrong AUDIOKIT_BOARD__. There are 2 versions of the __AI Thinker AudioKit board__: new newer ones use a ES8388 audio chip (use 5), the older ones an AC101 (use 6). Unfortunately both of them are v2.2. I think you have an old board, so just change the value to 6 in the configuration as indicated in the [readme](https://github.com/pschatzmann/arduino-audiokit) of the project.

- Question: __The AI Thinker AudioKit 2957 has a low max volume on speakers as well as headphones.__

   -> Solution: You can try to update the es8388_set_voice_volume() method in main/src/audio_driver/es8388/es8388.c

```
esp_err_t es8388_set_voice_volume(int volume) {
  esp_err_t res = ESP_OK;
  if (volume < 0) volume = 0;
  else if (volume > 100) volume = 100;
  volume /= 3;
  res = es_write_reg(ES8388_ADDR, ES8388_DACCONTROL4, volume);
  res |= es_write_reg(ES8388_ADDR, ES8388_DACCONTROL5, volume);
  res |= es_write_reg(ES8388_ADDR, ES8388_DACCONTROL24, volume);
  res |= es_write_reg(ES8388_ADDR, ES8388_DACCONTROL25, volume);
  res |= es_write_reg(ES8388_ADDR, ES8388_DACCONTROL26, volume);
  res |= es_write_reg(ES8388_ADDR, ES8388_DACCONTROL27, volume);
  return res;
}
```




