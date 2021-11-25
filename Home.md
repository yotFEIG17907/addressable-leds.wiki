## Overview

Previously I got these going with an Arduino, want to switch now to Python on the Raspberry PI. I already had it running on the Raspberry PI using Java.

I got a few WS2801 strings from LadyAda: [https://learn.adafruit.com/12mm-led-pixels/](https://learn.adafruit.com/12mm-led-pixels/)

My original website is on the MacMini; I mirrored it to the Windows VM on the iMAC using HTTrack.

## Pin connections for the PI

The significant pin connections are:

* SPI MOSI 19
* SPI MISO 21
* SPI SCLK 23
* GROUND 6, 9, 14, 20, 25
* 5V 2, 4
* 3.3V 1, 17
* SPI CE0 24 (To control slave 0)
* SPI CE1 26 (To control slave 1) 

```
RED  +5v -- Connect to LED PSU
BLUE GND -- Connect to LED PSU and to pin 25 on Pi
GREEN CLK (clock) (pin 23 - SCLK)
YELLOW SDI (data) (pin 19 - SPI MOSI)
```

Plan on powering the LEDs from their own power supply, the grounds for the Pi and the LEDs will be tied together but the power lines will be separate. Need to install the driver for the SPI 

```
sudo modprobe spi_bcm2708
sudo chown `id -u`.`id -g` /dev/spidev0.*
```

# Power

There are 3 strands of 25 12 mm LEDs, 60 mA per LED maximum, 4.5A when all 75 are lit full on white. The PSU is 5V 10A.