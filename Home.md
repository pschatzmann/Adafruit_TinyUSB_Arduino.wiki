This fork contains the implementation for the support of Audio. 
For a start this functionality has been activated for the RP2040 only. 

I recommend to test it with PlatformIO because the installation is quite simple.
Here is the platformio.ini:
```
[env:pico]
platform = https://github.com/maxgerhardt/platform-raspberrypi.git
board = pico
framework = arduino
board_build.core = earlephilhower
; board_build.f_cpu = 133000000L
; Adafruit TinyUSB
build_flags = -DUSE_TINYUSB
lib_deps=https://github.com/pschatzmann/Adafruit_TinyUSB_Arduino.git#Audio
```
and here is the related minimal sketch

```C++
#include <Arduino.h>
#include "Adafruit_TinyUSB.h"

Adafruit_USBD_Audio usb;

size_t readCB(uint8_t* data, size_t len, Adafruit_USBD_Audio& ref) {
  int16_t* data16 = (int16_t*)data;
  size_t samples = len / sizeof(int16_t);
  size_t result = 0;
  // generate random stereo data
  for (int j = 0; j < samples; j+=2) {
    data16[j] = random(-32000, 32000);
    data16[j+1] = random(-32000, 32000);;
    result += sizeof(int16_t)*2;
  }
  return result;
}

void setup() {
  Serial.begin(115200);

  // Start USB device as Audio Source
  usb.setReadCallback(readCB);
  usb.begin(44100, 2, 16);
}

void loop() {
  // use LED do display status
  usb.updateLED();
}
```

[_Arduino RP2040 Installation Instructions_](https://github.com/pschatzmann/Adafruit_TinyUSB_Arduino/wiki/Arduino-RP2040-Installation-Instructions)
