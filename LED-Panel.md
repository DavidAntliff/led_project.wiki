## LED Devices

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
