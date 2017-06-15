# Control Device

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

#### Boards

* [Sparkfun Thing](https://www.sparkfun.com/products/13907)
* [Nano32](http://www.gravitech.us/naiotdebo4mb.html) - no response, avoid.
* [Wemos Lolin32](http://hackaday.com/2017/05/03/hands-on-hot-new-wemos-esp-32-breakout/) - likely to be silicon version 0.

# LED devices

* [APA102 datasheet](https://cpldcpu.files.wordpress.com/2014/08/apa-102-super-led-specifications-2013-en.pdf)
* [APA102C datasheet](https://cpldcpu.files.wordpress.com/2014/08/apa-102c-super-led-specifications-2014-en.pdf)
* [SK9822 datasheet](http://www.szledcolor.com/download/SK9822%20LED.pdf)

[Understanding the APA102 SuperLED](https://cpldcpu.com/2014/11/30/understanding-the-apa102-superled/)

[SK9822 - A Clone of the APA102?](https://cpldcpu.com/2016/12/13/sk9822-a-clone-of-the-apa102/)

## Comparison

"The APA102C comes in a package very similar to the WS2812, while the APA102 comes in a package with an increased metallization area to improve heat conduction. The APA102 is more expensive, possibly owed to the more complicated package" -- [source](https://cpldcpu.com/2014/08/27/apa102/)

Comparison table ([source](https://cpldcpu.com/2016/12/13/sk9822-a-clone-of-the-apa102/)):

    Device                      APA102                  SK9822
    Update                      Staggered               Simultaneous
    Update trigger              RGB data transmission   Reset frame (0x00000000)
    PWM Frequency               ~19 kHz                 ~4.7 kHz
    Global brightness control   PWM at ~440 Hz          Programmable current source
    Chip size                   ~1 mm²                  ~0.65 mm²

### APA102 refresh rate

The APA102 updates each LED at the same time it is programmed. This results in a staggered update across all LEDs. The SK9822 updates all LEDs simultaneously.

There are 32 bits (clocks) per pixel, then 256 pixels are updated in approximately 256 * 32 = 8192 cycles.

At an SPI rate of 4 MHz, this is equivalent to 0.002048 seconds, or 2.05 ms. This allows for a refresh rate up to 488 Hz.

For a refresh rate of 100 Hz (10.0 ms), this implies that the SPI rate must be at least 820 kHz.

For a refresh rate of 30 Hz (33.3 ms), this implies that the SPI rate must be at least 245 kHz however this will provide noticeable "rastering".

Therefore if APA102 devices are used with a 16x16 board, the SPI rate should be at least 1 MHz (122 Hz, 8.2 ms).

# Pre-made Arrays

## 14x14 panel, 20mm Pitch

* [20mm 14x14 panel](https://www.aliexpress.com/item/P20-APA102-full-color-RGB-indoor-LED-Display-unit-panel-14-14pixels-280mm-280mm-Aluminum-plate/1998120344.html) - APA102, 47W.
* [20mm 14x14 panel](https://www.aliexpress.com/item/1X-New-arrival-P20-SK9822-fiber-board-plate-RGB-full-color-196-pixels-matrix-LED-screen/32734460607.html) - SK9822, 59W.
* [APA-P20-14X14H](http://neon-world.com/en/product_detail.php?cid=67&id=149) - [Datasheet](http://neon-world.com/uploads/soft/20161101/1478004156.pdf)

## 16x16 panel, 20mm Pitch

* [APA-P20-16X16H](http://neon-world.com/en/product_detail.php?cid=67&id=150) - [Datasheet](http://neon-world.com/uploads/soft/20161101/1477999112.pdf) - APA102, 51W.

## 16x16 flexible panel, 16.67mm Pitch

* [APA102C](https://www.aliexpress.com/item/30-24-pixels-RGB-full-color-APA102C-Flexible-LED-Pixel-Panel-Light-DC5V-panel-size-50cm/32714366621.html) - customise for 16x16, ~US$33.

## 8x8 flexible panel, 16.67mm Pitch

* [APA102C](https://www.aliexpress.com/item/30-24-pixels-RGB-full-color-APA102C-Flexible-LED-Pixel-Panel-Light-DC5V-panel-size-50cm/32714366621.html) - customise for 8x8, ~US$9.

# Power Supplies

An external power supply is probably more convenient in that the power supply can be reused with other projects. It is also easier to replace should it fail or be insufficient to supply the project.

47W requires 10A 5V power supply:

[Ray Wu](https://www.aliexpress.com/store/701799) recommends 0.2W per APA102C. For 256 LEDs that would suggest a 75W power supply for sufficient overhead.

* [5V 10A switching power supply](https://www.adafruit.com/product/658)
* [5V 20A internal](https://www.aliexpress.com/item/1X-High-quality-AC-to-DC-led-power-supply-5V-20A-LED-switch-power-supply-100W/32628101243.html)
* [5V 15A external](https://www.aliexpress.com/item/1X-high-quality-DC5V-6A-10A-15A-LED-Power-adapter-for-LED-strip-light-driver-free/32813745098.html)
* [5V 15A 75W internal](https://www.aliexpress.com/store/product/NES-75-5-5V-75W-meanwell-switch-mode-led-power-supply-AC100-240V-input-5V-75W/701799_2037981027.html)

