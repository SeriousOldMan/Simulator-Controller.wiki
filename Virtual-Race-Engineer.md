## Introduction

Welcome to Jona, the world first fully interactive virtual race engineer for race car simulations.

Ok, enough marketing bullshit. Jona is a chat bot with a special knowledge about racing. It uses the telemtry data provided by a simulation game and a large domain specific rule set to derive its knowledge from there. Using this knowledge, Jona can give you information about the current state of your car (temperatures, pressures, remaining laps, upcoming pitstops, and so on), and is capable to recommend settings for the next pitstop. Using the Pitstop MFD handling for *Assetto Corsa Competizione* introduced with Release 2.0, Jona is capable to setup a pitstop without user interaction completely on its own.

As said, Jona is a voice chat bot and therefore you can control Jona completely by voice. Before we dig deeper into the inner mechanics of Jona, we will start with a typical dialog with Jona, to give you an understanding of the capabilities.

### A typical dialog

**Jona: "Hi, here is Jona, your race engineer today. You can call me anytime if you have questions. Good luck."**

(You hear this or a similar phrase, whenever Jona is ready to interact with you. Typically this is at the beginning of the second lap in a race. From now on Jona might call you, when important information are available, or you can call her/him anytime using one of the key phrases - see the section about [phrase grammars](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#phrase-grammars) on that.)

**Driver: "Tell me the tyre temperatures."**

**Jona: "We have a blue screen here. Windows XP is crap. Give me a minute."**

(This answer, or a similar one, means, that Jona does not have enough data at the moment to answer your question. Typically, Jona needs to laps at the beginning of the race or after a pitstop, to be completely up and running)

(A lap later...)

**Driver: "Tell me the tyre temperatures."**

**Jona: "We have the following temperatures: Front left 87. 85 Degrees in the front right tyre. Rear left 93. 91 rear right."**

(You can ask for other information as well. See the section about [phrase grammars](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#phrase-grammars) for more information.)

(A few laps later...)

**Jona: "Warning. Only 3 laps before you will run out of fuel. Should I update the pitstop strategy now?"**

(With this question, Jona asks, if you want to start the preparation process for the upcoming pitstop.)

**Driver: "No thank you."**

(We are brave and will take another lap.)

**Jona: "Okay. Call me when you are ready."**

(As you can see, Jona always acjknowledges what you said. This helps you to check, whether Jona did understood you correctly.)

(A lap later...)

**Jona: "What are you doing? You are running out of fuel. We should prepare for a pitstop, Okay?"**

**Driver: "Yes go on."**

**Jona: "Okay, give me a second."**

(A few moments later...)

**Jona: "Jona here. I recommend this for pitstop number one: ..."**

(Jona gives you a complete overview over all the settings, that were derived for the upcoming pitstop, refueling, tyre compound, pressures, repairs, and so on.)

(Maybe you have some corrections...)

**Driver: "Can we decrease front right by zero point two?"**

**Jona: "The pressure of the front right tyre shall be decreased by 0.2 PSI, is that correct?"**

**Driver: "Yes please"**

(A moment later...)

**Jona: "I updated the pitstop plan like you said. Anything else?"**

**Driver: "No thank you"**

**Jona: "Understood. I am here."**

(The pitstop is now planned, but still not locked in. We are brave and stay out for the last lap...)

**Jona: "Warning. You will run out of fuel in one lap. You should come in immediately. Shall I instruct the pit crew?"**

(With the last question, Jona aks, whether the pitstop plan shall be locked in.)

**Driver: "Ok, let's go on."**

**Jona: "Okay, I will let the crew prepare everything immediately."**

(A few moments later...)

**Jona: "We are ready for the pitstop. You can come in."**

(The Pitstop MFD window of *Assetto Corsa Competizione* comes to life and all the data is input automatically. See the section about the [pitstop handling](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#the-pitstop) for more information.)

(You enter the pit and bring the car to a stop.)

**Jona: "Okay, let the crew do their job. Check ignition, relax and prepare for engine restart."**

(And now you are ready for your next stint...)

To have a perfect session like this one, you must have a perfect setup for voice recognition. I strngly recommend using a headset, since alien noises might lead to false positives in Jonas voice recognition. Please see the section on [troubleshooting](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#troubleshooting), if you need some tips.

## Installation

### Installation of additional Voices

Almost every Windows installation already has builtin support for voice generation (called TTS, aka text-to-speech). If you want to install different libraries (and Jona will use all of them according to the configured language), you might want to install some additional packages. Depending on your Windows license you can do this on the windows settings dialog as described in the [Microsoft documentation](https://support.microsoft.com/en-us/office/how-to-download-text-to-speech-languages-for-windows-10-d5a6b612-b3ae-423f-afa5-4f6caf1ec5d3) ([German version](https://support.microsoft.com/de-de/office/herunterladen-von-text-zu-sprache-sprachen-f%C3%BCr-windows-10-d5a6b612-b3ae-423f-afa5-4f6caf1ec5d3)). The current version of Jona comes with translations for English and German, as these are the languages supported by Simulator Controller out of the box. Therefore I recommend to install voices for these languages at least.

### Installation of Speech Recognition Libraries

## Interacting with Jona

### Phrase grammars

### Interaction states

### Jonas Memory

### Race Settings

### The pitstop

## Telemetry Integration

The most important part of the knowledge of Jona comes from the telemtry information of the simulation game. As said, a data provider for *Assetto Corsa Competizione* exists and is used by the ACC plugin to load the data and hand it over to Jona. A small spplication "ACC SHM Reader.exe", which is located in the *Binaries* folder, is used to acquire the data. This reader ist run periodically and outputs the following data:

	[Car Data]
	AirTemperature=24.9965
	BodyworkDamage=0, 0, 0, 0, 0
	FuelRemaining=9.39671
	RoadTemperature=31.8178
	SuspensionDamage=0, 0, 0, 0
	TyreCompound=Wet
	TyrePressure=27.1306, 27.3363, 27.166, 27.5029
	TyreTemperature=82.8184, 71.4197, 86.3127, 77.3212
	[Race Data]
	Car=mclaren_720s_gt3
	DriverName=BigO
	DriverNick=TBO
	FuelAmount=125
	Track=Barcelona
	[Stint Data]
	Active=true
	InPit=false
	LapBestTime=110091
	LapLastTime=110091
	Laps=2
	TimeRemaining=2.47009e+06
		
The shared memory of *Assetto Corsa Competizione* provides a lot more information, but this is all that is needed for Jona at the momemnt. Future versions of Jona will incorporate more data, as Jona gets smarter. Unfortunately, the shared memory interface of *Assetto Corsa Competizione* does not provide any weather information, car setup information at the moment, but time will tell.

The ACC plugin writes this information to a temporary file and hands it over to Jona for each new lap. A special case is the flag *InPit*. If this is found to be *true*, the driver is currently in the pit. In this case, the ACC plugin informs Jona, that a pitstop is currently been undertaken, by raising the corresponding event. Another special case is the flag *Active* which is used to detect, whether you are in a simulation (race, training, whatever) right now.

Note: If you are a developer and want to take the challenge to adopt Jona to a different simulation game, you are welcome. You can use the ACC plugin code and the above file format as a blueprint. Please feel free to contact me, if you have questions. I would be happy to integrate plugins for other simulation games into Simulator Controller in the future.

## Troubleshooting

The biggest hurdle to overcome, when using Jona, is to find a satisfying setting for voice recognition. Here are some tipps:

  - I strongly recommend to use a head set. Although it is possible, and I have tested it myself, to talk to Jona using a desktop or webcam microfone, while the V12 sound from the Aston Martin is hammering from the speakers, you will get a couple of false positives in this scenario. You have been warned...
  - Even when using headset, you might get false positives. The reason for that typically is a too sensitive microphone level. Reduce the input level of the microphone as low as possible in the Windows audio devices settings.
  - If voice recognition is not working at all, you might need to unblock the DLLs. Follow the instructions in the [installation section](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#installation-of-speech-recognition-libraries) above.
  - Most import: Learn the phrases, which are defined as input for Jona. Sometimes, only a somewhat different pronounciation is needed and everything is fine. As a last line of defence, define your own input grammar as described above in the section about [phrase grammars](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#phrase-grammars). But doing this makes your upgrade path for future versions much more complicated. 

Beside that, when you encounter false recommendations from Jona, you might take a look into the brain of Jona, to see, why Jona arrived at those conclusions. You can do this by eenabling "Debug" mode in the configuration. When you are then usign Jona again, it will periodically dump its knowledge to the file "Race Engineer.knowledge" in the folder *Simulator Controller\Temp* that resides in your user documents folder.

And last, but not least, you might have a problem with the Shared Memory Reader for *Assetto Corsa Competizione*. Please check, if a file "SHM.data" exists in the *Simulator Controller\Temp\ACC Data* folder, which is located in your user documents folder. If this file does not exist, you might try a complete reinstall.
  