# LED devices

* [APA102](https://cpldcpu.com/2014/11/30/understanding-the-apa102-superled/)
* [SK9822](https://cpldcpu.com/2016/12/13/sk9822-a-clone-of-the-apa102/)

## Comparison

    Device                      APA102                  SK9822
    Update                      Staggered               Simultaneous
    Update trigger              RGB data transmission   Reset frame (0x00000000)
    PWM Frequency               ~19 kHz                 ~4.7 kHz
    Global brightness control   PWM at ~440 Hz          Programmable current source
    Chip size                   ~1 mm²                  ~0.65 mm²


# Pre-made Boards

## 20mm 14x14 panel

[20mm 14x14 panel](https://www.aliexpress.com/item/P20-APA102-full-color-RGB-indoor-LED-Display-unit-panel-14-14pixels-280mm-280mm-Aluminum-plate/1998120344.html)

47W requires 10A 5V power supply:

* [5V 10A switching power supply](https://www.adafruit.com/product/658)
