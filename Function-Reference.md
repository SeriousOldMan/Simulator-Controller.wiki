### Configurations
Configurations are used to store a definition or the state of an object to the file system. Configurations are organized as maps divided by sections or topics. Inside a section, you may have an unlimited number of values referenced by keys. Keys may have Configuration maps are typically stored in *.ini files, therefore the character "=" is not allowed in keys or values written to a configuration map. Keys themselves may have a complex, pathlike structure. See [ConfigurationItem.descriptor](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Class-Reference#class-method-descriptorrest-values) for reference.

#### *newConfiguration()* ([Functions.ahk](https://github.com/SeriousOldMan/Simulator-Controller/blob/main/Sources/Includes/Functions.ahk))
Returns a new empty configuration map. The configuration map is not derived from a public class and may be accessed only through the functions given below. 

#### *getConfigurationValue(configuration :: ConfigurationMap, section :: String, key :: String, default := false)
Returns the value defined for the given key or the *default*, if no such key has been defined.

#### *getConfigurationSectionValues(configuration :: ConfigurationMap, section :: String, default := false)*
Retrieves all key / value pairs for a given section as a map. Returns the *default*, if the section does not exist.

#### *setConfigurationValue(configuration :: ConfigurationMap, section :: String, key :: String, value)*
Stores the given value for the given key in the configuration map. The value must be convertible to a String representation.

#### *readConfiguration(configFile :: String)*
Reads a configuration map from an *.ini file.

#### *writeConfiguration(configFile :: String, configuration :: ConfigurationMap)*
Stores a configuration map in the given file. All previous content of the file will be overwritten.

***