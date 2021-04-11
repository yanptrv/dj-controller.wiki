# How to program an audio player?
## Audio manipulation
For our project, we've got to create an audio player and we've chosen Python3 as our programming language for it.
The problem is that we have to choose the way we will manipulate the sound and mainly the module we will use for that.
There are several choices:
* native player - depends on the system installed audio players which is a big problem
* [playsound](https://pypi.org/project/playsound/) module - can play .mp3 and .wave files which is not enough
* [pydub](https://pypi.org/project/pydub/) - simple, high level, but depends on PyAudio and ffmpeg and has different commands for different file types which makes new problems
* snack sound kit - depends on [Tkinter](https://pythonbasics.org/tkinter/) which is a GUI module and we will need a GUI to make the player so that's a plus
* [audioplayer](https://pypi.org/project/audioplayer/) module - on first glance looks like it has everything needed, but supports only 3 to 4 file formats

## Graphical Interface
There is another problem - how will we make the GUI?
I'm hesitating between two variants (modules):
* [Tkinter](https://pythonbasics.org/tkinter/) - which we mentioned earlier
* [PyGame](https://pypi.org/project/pygame/) - module for game making in python, might be overkill in our situation

## Conslusion
In conclusion, I think it will be most easy and optimal to use snack sound kit because it looks simple enough and has support for 8 audio file formats and [Tkinter](https://pythonbasics.org/tkinter/) because it's enough for what we need and snack is made to work with it easily.