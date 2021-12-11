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

I made up a JST-4 male to connect to one end of the chain of LEDs, over the years I purchased multiple strands, the wire colors are the same but the way they are connected to the plug is different.

On one end, female JST-4:
 * yellow, green, blue, orange

On the other end, male JST-4, 
 * blue, green, yellow, red

Hopefully, the colors mean the same thing and red == orange, I have used the strands like this before and they worked.

I made up a JST-4 male pre-wired connector and solder jumpers for the PI and another cable for the power

| LED colors | JST-4 Connector | PSU Socket | PI Jumpers | PI |
| - | - | - | - | - |
| RED +5v | Black | Black with White Stripe | n/c | n/c |
| BLUE Gnd | Blue | Black | Black | Pin 25 |
| GREEN CLK | Green | n/c | Green | Pin 23 SCLK |
| YELLOW SDI | RED | n/c | Yellow | Pin 19 MOSI |

For the Java version of this I used this driver in the PI
```
sudo modprobe spi_bcm2708
sudo chown `id -u`.`id -g` /dev/spidev0.*
```

# Power

There are 4 strands of 25 12 mm LEDs, 60 mA per LED maximum, 6A when all 100 are lit full on white. The PSU is 5V 10A.

# Development and testing

The initial plan is to run this on music-player, which is the PI-4. Maybe, if there is enough CPU a sound-to-light can be run.

Use this from Adafruit: [https://github.com/adafruit/Adafruit_CircuitPython_WS2801](https://github.com/adafruit/Adafruit_CircuitPython_WS2801)

Installed the Adafruit CircuitPython dependencies and the ws2801 library:
```bash
pip3 install adafruit-circuitpython-lis3dh
sudo pip3 install adafruit-circuitpython-ws2801
```

Then I tried this script, and it worked!! Had issue at first finding out what fields on board to use for the clock and data pins.

```python
import board
import time
import adafruit_ws2801

SDI = board.MOSI
CLK = board.SCLK
n_leds = 100
bright = 1.0

print("Create the leds gateway");
leds = adafruit_ws2801.WS2801(clock=CLK, data=SDI, n=n_leds, brightness=bright, auto_write=True)
leds.fill((0x80, 0x40, 0))
print("Leds filled")
wait_seconds = 5.0
print(f"Wait a bit {wait_seconds} seconds")
time.sleep(wait_seconds)
leds.fill((0, 0, 0))
print("All done...")
```

Also tried this one [https://tutorials-raspberrypi.com/how-to-control-a-raspberry-pi-ws2801-rgb-led-strip/](https://tutorials-raspberrypi.com/how-to-control-a-raspberry-pi-ws2801-rgb-led-strip/) which uses an older and deprecated Adafruit WS2801 library which 
also works.

Problems:
* Initially had the wrong pin names in the script, nothing lit. I checked all the wiring and the colors, and was about to put an 
oscilloscope on the outputs to check for signal when I stumbled across the correct names for the SCLK and MOSI pins and it worked.

# Sound to Light

Instead of doing FFT directly on the MP3 file it seems more flexible to attach a microphone to the PI and FFT on that, there are many examples of this. The values from the FFT will mapped to colors and displayed via the LED strands. There are a few examples of this.

Useful Links:
* [https://jared.geek.nz/2013/jan/sound-reactive-led-lights](https://jared.geek.nz/2013/jan/sound-reactive-led-lights)
* [https://makersportal.com/blog/2018/8/23/recording-audio-on-the-raspberry-pi-with-python-and-a-usb-microphone](https://makersportal.com/blog/2018/8/23/recording-audio-on-the-raspberry-pi-with-python-and-a-usb-microphone)
* [https://forums.raspberrypi.com/viewtopic.php?t=35838&start=25](https://forums.raspberrypi.com/viewtopic.php?t=35838&start=25)
* FFT on sampled audio: [https://www.benchodroff.com/2017/02/18/using-a-raspberry-pi-with-a-microphone-to-hear-an-audio-alarm-using-fft-in-python/](https://www.benchodroff.com/2017/02/18/using-a-raspberry-pi-with-a-microphone-to-hear-an-audio-alarm-using-fft-in-python/)

## Connecting the microphone and sampling sound

Plug in the USB microphone then do this

```bash
lsusb -t
```
which will show this
```
pi@music-player:~/proj/leds/src $ lsusb -t
/:  Bus 02.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/4p, 5000M
    |__ Port 2: Dev 5, If 0, Class=Mass Storage, Driver=usb-storage, 5000M
/:  Bus 01.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/1p, 480M
    |__ Port 1: Dev 2, If 0, Class=Hub, Driver=hub/4p, 480M
        |__ Port 1: Dev 4, If 0, Class=Audio, Driver=snd-usb-audio, 12M
        |__ Port 1: Dev 4, If 1, Class=Audio, Driver=snd-usb-audio, 12M
        |__ Port 1: Dev 4, If 3, Class=Human Interface Device, Driver=usbhid, 12M
```
The "Class=Audio" indicates the microphone has been recognized.

The package to use is `pyaudio`, this failed to install on the MAC, required libraries not found. I do not want to install these on the
MAC and risk messing up OSX so will only install on the PI.

```bash
sudo apt-get install libportaudio0 libportaudio2 libportaudiocpp0 portaudio19-dev
sudo pip3 install pyaudio
```

Using the Remote Editing feature in PyCharm, this is nice because it provides auto-completion even
though the pyaudio package exists only on the PI/

Test #1, this lists the available devices, there are a lot of them, include the "USB Lavalier Microphone" which
is the one to use.

```python
import pyaudio
p = pyaudio.PyAudio()
for ii in range(p.get_device_count()):
    print(p.get_device_info_by_index(ii).get('name'))
```

Followed this with `recordtest.py` and recorded 10 seconds of audio to a WAV file and played it back successfully.

## FFT
