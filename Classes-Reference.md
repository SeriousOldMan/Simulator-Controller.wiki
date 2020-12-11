## [Abstract] ConfigurationItem ([Classes.ahk](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/Sources/Includes/Classes.ahk))

This is the base class for all objects, that can be stored to or retrieved from a configuration file. Generally, configurations are maintaned by the setup tool (*). During runtime, all configuration items are accessible through the global constant *kSimulatorConfiguration*.

### Public Properties

#### *Configuration[]*
The configuration map, this item belongs to, or *false*, if the item wasn't created from a configuration.

### Public Methods

#### *__New(configuration :: ConfigurationMap := false)*
If the optional configuration map has been supplied, the method loadFromConfiguration will be invoked automatically.

#### *loadFromConfiguration(configuration :: ConfigurationMap)*
May be overriden by a subclass to read and initialize the item instance variables from the given configuration map.

#### *saveToConfiguration(configuration :: ConfigurationMap)*
Typically invoked by the setup tool, this method needs to write the item state to the configuration map. Implementations may generally look like this:

	saveToConfiguration(configuration) {
		base.saveToConfiguration(configuration)
		
		descriptor := this.Descriptor
		
		for ignore, trigger in this.Trigger {
			setConfigurationValue(configuration, "Controller Functions", descriptor . "." . trigger, this.Hotkeys[trigger, true])
			setConfigurationValue(configuration, "Controller Functions", descriptor . "." . trigger . " Action", this.Actions[trigger, true])
		}
	}

#### [Class Method] *descriptor(#rest values)*
Returns a descriptor string to identify a configuration item in a configuration map. For example, calling *ConfigurationItem.descriptor("Button", 5)* yields "Button.5" as its result.

#### [Class Method] *splitDescriptor(descriptor :: String)*
Returns an array with all different parts of the supplied descriptor string.

***

## Application ([Classes.ahk](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/Sources/Includes/Classes.ahk))
This configuration item represents an application on the current Windows installation.

### Based upon [ConfigurationItem](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Classes-Reference#abstract-configurationitem-classesahk)

### Public Properties

#### *Application[]*
Returns the logical name of this application.

#### *ExePath[]*
Returns the name of the executable file in the file system.
	
#### *WorkingDirectory[]*
Returns the directory, where the application will be executed.
	
#### *WindowTitle[]*
Returns the pattern used to identify an active window for the given application. Fully supports the AutoHotkey *winTitle* syntax. See the AutoHotkey [documentation](https://www.autohotkey.com/docs/misc/WinTitle.htm) for reference.
	
#### *SpecialStartup[]*
Returns the name of a script function to be invoked as a special startup method, or false, if no special startup method is applicable. Special startup methods may be defined to perform some additional tasks, after an application has been started, or to provide a custom splash screen, for example. See the [ACC Plugin](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/Sources/Controller/Plugins/ACC%20Plugin.ahk) for an example of a custom splash screen.

#### *SpecialShutdown[]*
Returns the name of a script function to be invoked as a special shutdown method, or false, if no special shutdown method is applicable. Ses the ACC Plugin mentioned above for an example as well.
	
#### *SpecialIsRunning[]*
Returns the name of the special script function used to test whether the application is running, or false, if no special method is applicable.
	
#### *CurrentPID[]*
If the application is running and has been started by the *startup* method below, this property returns the Windows process id associated with the running process.

### Public Methods

#### *__New(application :: String, configuration :: ConfigurationMap := false, exePath :: String := "", workingDirectory :: String := "", windowTitle :: String := "", specialStartup :: String := "", specialShutdown :: String := "", specialIsRunning :: String := "")*
Constructs a new configurable application item. If the configuration argument is not supplied or *false*, all properties may be set with corresponding arguments.

#### *startup(special :: Boolean := true, wait :: Boolean := false, options :: String := "")*
Starts the given application and returns the process id. If *special* is supplied and *false*, a potential special startup method will not be used. If *wait* is supplied and *true*, the call to *startup* will wait until the application terminates and the result code will be returned instead of the process id. *options* are passed to the underlying [*Run* or *RunWait*](https://www.autohotkey.com/docs/commands/Run.htm) command of AutoHotkey.

#### *shutdown(special :: Boolean := true)*
Stops the given application, potentially using a special method, if defined and not suppressed by supplying *special* as *false*.

#### *isRunning(special :: Boolean := true)*
Returns *true*, if the application is currently running, potentially using the defined special function.

#### [Class Method] *run(application :: String, exePath :: String, workingDirectory :: String, options :: String := "", wait :: Boolean := false)*
Low level method to start Windows applications. See above functions for an explanation of all the parameters.

***
