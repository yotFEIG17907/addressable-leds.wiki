## Overview

Want to develop the peak detection algorithm on the MAC where visual tools can be used to check what the programs are doing. Step 1 is to install PyAudio.

Following this example: [https://www.youtube.com/watch?v=AShHJdSIxkY](https://www.youtube.com/watch?v=AShHJdSIxkY)

## Installing PyAudio

Followed the instructions here; [https://medium.com/@wagnernoise/installing-pyaudio-on-macos-9a5557176c4d](https://medium.com/@wagnernoise/installing-pyaudio-on-macos-9a5557176c4d)

I'm using the instructions that installed HomeBrew, there is an alternative approach that installs Xcode but I didn't want to install all those.

* Need to install HomeBrew ([https://brew.sh](https://brew.sh)
* Then `brew install portaudio`
* Then `pip install PyAudio`

Then run this program to list the available input devices:

```python
import pyaudio
p = pyaudio.PyAudio()
for ii in range(p.get_device_count()):
    print(f"Index {ii} : {p.get_device_info_by_index(ii).get('name')}")
```

And this outputs:

```
Index 0 : Built-in Microphone
Index 1 : Built-in Output
Index 2 : USB Lavalier Microphone
Index 3 : Movavi Sound Grabber
```

This tells me that the index of the external microphone I want to use is #2, same as on the Raspberry PI.

# Music Analysis

The visual representation confirmed what I see with the LED strands, the spectrum is pretty must constant over the entire frequency range, there are no significant peaks for most music sources and certainly nothing that picks out the beats. I realize now that what I want is to have LEDs that flicker to the beat and the FFT is only part way there; but the FFT needs to be analyzed further to pick out the beats, I need "onset" detection.

Some links
* [https://www.freecodecamp.org/news/use-python-to-detect-music-onsets/](https://www.freecodecamp.org/news/use-python-to-detect-music-onsets/)
* [http://carlhenrik.com/COMSM0111/bin/dissertations/il8998.pdf](http://carlhenrik.com/COMSM0111/bin/dissertations/il8998.pdf)
* [https://www.analyticsvidhya.com/blog/2018/02/audio-beat-tracking-for-music-information-retrieval/](https://www.analyticsvidhya.com/blog/2018/02/audio-beat-tracking-for-music-information-retrieval/)

Python on its own is too slow for this, cannot process all the data so missing some of the signal. Can see the using an online metronome, the display doesn't react to all the beats. And need to run stream.read with exception-on-overflow set False. One approach that would work would be to analyze a music file offline and generate a beat timeline, then use that timeline synchronized with replay of the same file to control the LEDs; not as easy as processing a live stream from the microphone but doable in Python.