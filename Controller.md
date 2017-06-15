## Requirements

* Hardware support for SPI 1-4MHz.
* WiFi 2.4 GHz.
* Bluetooth 4.x.
* CPU speed and memory: not yet determined.

## Candidates

### ESP32

[ESP32-based](https://espressif.com/en/products/hardware/esp32/overview) devices provide WiFi and Bluetooth.

#### Links

* [esp32.net](http://esp32.net/)
* [esp32.com Forum](https://www.esp32.com/)

#### Features

* Tensilica Xtensa 32-bit LX6
* Dual core (except ESP32-S0WD).
* 240 MHz (600 DMIPS).
* 448 KiB ROM.
* 520 KiB SRAM.
* 2 MiB onboard flash (only ESP32-D2WD).
* Supports up to 4x16 MiB of external QSPI flash and 8 MiB SRAM.
* Capacitive touch sensor
* ADCs, DACs, I2C, UART, CAN 2.0, SPI, I2S, RMII, PWM.
* Security.

Watch out for silicon revision 0 vs 1. [Differences](http://www.espressif.com/sites/default/files/documentation/eco_and_workarounds_for_bugs_in_esp32_en.pdf).

"All chips with date code after 1714 are guaranteed to be post-ECO." -- [source](https://www.esp32.com/viewtopic.php?t=1358#p6181)

#### Boards

* [Sparkfun Thing](https://www.sparkfun.com/products/13907)
* [Nano32](http://www.gravitech.us/naiotdebo4mb.html) - no response, avoid.
* [Wemos Lolin32](http://hackaday.com/2017/05/03/hands-on-hot-new-wemos-esp-32-breakout/) - likely to be silicon version 0.
