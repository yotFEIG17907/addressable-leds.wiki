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
