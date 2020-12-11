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

#### *[Class Method] descriptor(#rest values)*
Returns a descriptor string to identify a configuration item in a configuration map. For example, calling *ConfigurationItem.descriptor("Button", 5)* yields "Button.5" as its result.

#### *[Class Method] splitDescriptor(descriptor :: String)*
Returns an array with all different parts of the supplied descriptor string.

***
