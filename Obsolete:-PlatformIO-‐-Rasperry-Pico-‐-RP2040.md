```
[env:pico]
platform = https://github.com/maxgerhardt/platform-raspberrypi.git
board = pico
framework = arduino
board_build.core = earlephilhower
build_flags = -DUSE_TINYUSB
lib_deps=https://github.com/pschatzmann/Adafruit_TinyUSB_Arduino.git#Audio
```
