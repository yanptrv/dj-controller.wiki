## Audio manipulation
We've got to create an audio player and we've chosen Python3 as our programming language for it.
We have to choose the way we will manipulate the sound and mainly the module we will use for that.
There are several choices:
* native player - depends on the system installed audio players which is a big problem
* [playsound](https://pypi.org/project/playsound/) module - can play .mp3 and .wave files which is not enough
* [pydub](https://pypi.org/project/pydub/) - simple, high level, but depends on PyAudio and ffmpeg and has different commands for different file types which makes new problems
* snack sound kit - depends on [Tkinter](https://pythonbasics.org/tkinter/) which is a GUI module and we will need a GUI to make the player so that's a plus but doesn't have good documentation and enough examples which will make it harder to work with
* [audioplayer](https://pypi.org/project/audioplayer/) module - on first glance looks like it has everything needed, but after some experimentation, I saw that it is not well enough made to do the work
* [PyGame.mixer](https://www.pygame.org/docs/ref/mixer.html) - PyGame module for loading and playing sounds. A little bit complex, but has good documentation, enough examples, and many possibilities. Depends on [PyGame](https://pypi.org/project/pygame/) which is a GUI module.
* [Python-VLC](https://pypi.org/project/python-vlc/) - An open-source module for playing different types of media. It does not have good documentation but is easy to understand. Supports many file formats.

## Graphical Interface
There is another problem - how will we make the GUI?
I'm hesitating between two variants (modules):
* [Tkinter](https://pythonbasics.org/tkinter/) - which we mentioned earlier, doesn't have good documentation but has many examples and tutorials which are helpful
* [PyGame](https://pypi.org/project/pygame/) - which we mentioned too. A module for game making in python that has its own sound manipulation modules and a good documentation

## Conslusion
After some experimenting, I found that only one sound manipulation module will not do the work. So I chose [PyGame.mixer](https://www.pygame.org/docs/ref/mixer.html) and [Python-VLC](https://pypi.org/project/python-vlc/) because they turned out to be the only ones that have the needed functionalities.
For GUI I chose [Tkinter](https://pythonbasics.org/tkinter/) because it is easier to use than [PyGame](https://pypi.org/project/pygame/) in my opinion.