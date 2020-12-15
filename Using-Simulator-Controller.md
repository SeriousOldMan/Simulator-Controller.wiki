Using Simulator Controller is quite easy. The most difficult part will be the setup, but fortunately, this has to be done only once. Please see the extensive [Installation & Setup](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Installation-&-Setup) guide on more information about this task.

Once you have setup and configured everything for your simulation rig, there are two applications, which you will use while having fun with your simulation rig. Both applications are located in the *Binaries* folder. Normally, you will run *Simlator Startup.exe* to set the stage for everything and therefore it might be a good idea to place a link to this application in the Windows Start menu. Using the [setup tool](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Installation-&-Setup#setup) you can also decide, whether this *Simulator Startup* will be run automatically whenever your PC is started. Depending on your concrete setup, *Simulator Startup* will then start all the configured component applications including *Simulator Controller.exe*, which will be responsible for the essential part, the control of all your simulation applications and simulator games using your hardware controller.

## Startup Process & Configuration

Before starting up, *Simulator Startup* checks the configuration information. If there is no valid configuration, the configuration and possibly also the setup tool will be launched automatically. You can trigger this anytime later for your convinience by holding down the Control key, when running *Simulator Startup*. The following configuration dialog will show up:

![](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/Documentation/Images/Configuration%20Tool.JPG)

With this configuration tool, which is also available as a separate application named *Simulator Configuration.exe*, you can change the runtime setiings for Simulator Controller. In contrast to the general setup, which configures all available components of your simulation rig setup, here you decide which of them you want to use for the next run and onward and how they should behave.

Beside maintaining this startup configuration, you can jump to the [setup tool](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Installation-&-Setup#setup) by clicking on the button "Setup...". This might be helpful, if you detect an error in your configuration or if you want to add a new simulation game, you just installed on your PC.

### Customizing Startup Configuration

In the first group, you can decide which of the core appications configured in the [Applications tab](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Installation-&-Setup#tab-applications) of the setup tool should be started during the startup process. Normally you want to start all of them, after all they are core applications, right? But there can be situations, where things might look a little bit different and these application are not needed or even would create problems. For example, you want to deactivate a voice control software, if you're taking part in an 24h race event and will have a voice chat with your team members. It might not be helpful, if your voice control software would misinterpret you and will stop your simulation while you are on your best lap of your life.

The second group lets you decide whether to start the different feedback components of your simulation rig. In the configuration, that is part of the standard distribution of Simulator Controller, feedback is handled by the ["Tactile Feedback"](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Plugins-&-Modes#plugin-tactile-feedback) and ["Motion Feedback"](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Plugins-&-Modes#plugin-motion-feedback) plugins, which on their side will use the [SimHub](https://www.simhubdash.com/) and [SimFeedback](https://www.opensfx.com/) applications to implement their functionalities. These two applications may be started in advance during the startup process, but they also can be started later from your hardware controller. Me, myself and I, for example, almost always start *SimHub* in advance, since I will always use vibration effects to get a better understanding about what my tires are doing, but I will start motion feedback later depending on the track and the kind of driving, I am in (training, racing, having fun with friends, and so on).

### Customizing Controller Notifications

### Have some fun...

## Using Simulator Controller

After closing the configuration dialog, the actual startup process begins. Normally, you will be greeted by a splash screen and will see a pogress bar which informs you about what the system is currently doing. If you decide to stop the startup process, you can do this by pressing Escape anytime. If you decide that you want to start your favorite simulation (the first one in the Simulators list (see the [General tab](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Installation-&-Setup#tab-general) in the setup tool) after the startup process has finished, you can do this, even if you haven't checked the startup option in the configuration dialog above, by holding down the Control key during the startup process.

After the startup process is completed, the splash screen of *Simulator Startup* may stay open, if a video is playing. You can close it by pressing Escape or it will disappear automatically, if a simulator has been started. But *Simulator Controller.exe* including all configured [plugins](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Plugins-&-Modes) has been started and now is in complete control of your simulation rig. Depending on your configuration, you will see the visual representation of your controller hardware, i.e. a button box.

![](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/Documentation/Images/Button%20Box%201.JPG)

Normally, the active mode on your hardware controller will be the "Launch" mode, so that you can launch additional applications by the touch of a button. For a complete documentation on everything available in the *Simulator Controller* application, please consult the documentation about [Plugins & modes](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Plugins-&-Modes).

## And now it's time

...too have some fun. If you like Simulator Controller and find it useful, I would be very happy about a small donation, which will help in further development of this software. Please see the [README](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/README.md) for a donation link. Thanks...
