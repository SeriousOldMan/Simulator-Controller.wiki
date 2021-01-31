## Introduction

### A typical dialog

## Installation

### Installation of additional Voices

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
		
The shared memory of *Assetto Corsa Competizione* provides a lot more information, but this is all that is needed for Jona at the momemnt.

## Troubleshooting

The biggest hurdle to overcome, when using Jona, is to find a satisfying setting for voice recognition. Here are some tipps:

  - I strongly recommend to use a head set. Although it is possible, and I have tested it myself, to talk to Jona using a desktop or webcam microfone, while the V12 sound from the Aston Martin is hammering from the speakers, you will get a couple of false positives in this scenario. You have been warned...
  - Even when using headset, you might get false positives. The reason for that typically is a too sensitive microphone level. Reduce the input level of the microphone as low as possible in the Windows audio devices settings.
  - If voice recognition is not working at all, you might need to unblock the DLLs. Follow the instructions in the [installation section](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#installation-of-speech-recognition-libraries) above.
  - Most import: Learn the phrases, which are defined as input for Jona. Sometimes, only a somewhat different pronounciation is needed and everything is fine. As a last line of defence, define your own input grammar as described above in the section about [phrase grammars](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Virtual-Race-Engineer#phrase-grammars). But doing this makes your upgrade path for future versions much more complicated. 

Beside that, when you encounter false recommendations from Jona, you might take a look into the brain of Jona, to see, why Jona arrived at those conclusions. You can do this by eenabling "Debug" mode in the configuration. When you are then usign Jona again, it will periodically dump its knowleddge to the file "Race Engineer.knowledge" in the folder *Simulator Controller\Temp* that resides in your user documents folder.

And last, but not least, you might have a problem with the Shared Memory Reader for *Assetto Corsa Competizione*. Please check, if a file "SHM.data" exists in the *Simulator Controller\Temp\ACC Data* folder, which is located in your user documents folder. If this file does not exist, you might try a complete reinstall.
  