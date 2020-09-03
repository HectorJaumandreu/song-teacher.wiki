This is a personal project and is under development. Please feel free to comment and contact if you think you can help to develop this idea.

# Song Teacher app
* Learn your acapella part on the go!
## Introduction
Song Teacher is a mobile app that helps you learning songs, without having to know any music. The only thing you need is a teach track with your part isolated. Ideally left or right. It can also work with two different files, one with your part solo and other without your part.
Song Teacher will recognise the pitch, tempo and lyrics from your teach track and will help you to learn it, keeping track of your progress, scoring your accuracy and focusing in the parts you are struggling with.
You will be able to see your song as a storyline with notes and duration represented as bars and your lyrics on the top.
First you will listen to your song and then you will be able to sing it getting a first assessment. Then the system will start with small bits of the song, playing them for you and then asking you to reproduce them. You will be able to sing while listening your part, full mix or part missing.

## The App
### Register:
 You will need to register an account so you can keep track of your songs. Pro option you can upload your songs and current best recording.

### Setup Song: 
Screen where you can choose the song you want to learn, including the files.
Options: 
Single file: Left – Right part with mix parts in the other side.
	Two files: One-part solo and other missing part
	Four files: Four solo parts, this will allow you to learn both.
Part predominant files will not be allowed.

The system will analyse the song identifying pitch and duration and building a “gameboard” that will be used to compare against once the learner start singing.

## Research

The idea is to work using Python as a base language for managing the sound stream and analyse it against the patterns. 
The plan is to use a very simple comparison against the learning tracks but as a future idea it could be an AI system as some patterns are difficult to get.
### Some libraries I have found to start with:
Find, install, and publish Python packages: http://pypi.org/
* Pith Tracker: crepe https://pypi.org/project/crepe/ 
* Full music library including pitch conversion, notation, music library, etc: Music21 https://pypi.org/project/music21/  Including full documentation in mit.edu website: http://web.mit.edu/music21/ 
* Easy start examples with music21 and py.game : https://www.makeartwithpython.com/blog/vocal-range-python-music21/ 
* Pitch detection and audio capabilities: aubio https://pypi.org/project/aubio/ 
* Bindings for PortAudio v19, the cross-platform audio input/output stream library. PyAudio https://pypi.org/project/PyAudio/ 


## Pitch estimators
There are several different Pitch estimator algorithms. They are based in different mathematical methods and others in AI.
* Halcyon https://github.com/Mak-Sim/Halcyon 
* crepe https://pypi.org/project/crepe/ 
* pypYIN: Pitch and note tracking in monophonic (a cappella) audio (Check this if it improves for the domain of the problem as the idea is to help a cappella singers. https://github.com/georgid/pypYIN 
* predominantmelodymakam https://github.com/sertansenturk/predominantmelodymakam 


There are also libraries for other programming languages as C++ but for simplicity we are going to focus just on Python.
### Other Libraries and applications 
* Library to manage music files (Read and Write): soundfile https://pysoundfile.readthedocs.io/en/latest/
* Found a similar application that works instead of with a recording with a score written in CapellaXML. This application runs on windows and can be found in https://shop.software-partners.co.uk/capella-music-software/ 

## Tooling
As a code editor I am going to use Visual Studio code as it is a free tool available in several platforms that can manage code for almost every language in the market.
We need to setup the environment to connect the code into a GIT repository.
The first mock-ups will run in windows mode but after that I will try to include the code in a mobile environment. However the first investigations had gone around React-native as a way of building mobile app interfaces and Bootstrap.

Have a look to R programming language as it is great for UIs. Creates beautiful animations, graphs, etc.

