# Getting Started


## EasyConfig

### Creating config
The core of Easy Config is the EasyConfig class. The constructor takes 1-3 arguments:
* **File/String rawConfigFile:** File Object or file path String to the location of the config file. This is required.

* **boolean loadAllValuesToMemory:** Boolean determines whether the EasyConfig instance loads all config values into memory during initialization. Default is false. This is not required.

* **boolean generateFile:** Boolean determines whether the config file is generated automatically during initialization if it doesn't exist. loadAllValuesToMemory must be false if false. Default is true. This is not required.

Thus your EasyConfig constructor might look something like this:

`
EasyConfig config = new EasyConfig("path/to/config.yml");
`

Or this:

`
EasyConfig config = new EasyConfig("path/to/config.yml", false, false);
`

When this object is created a Map is generated that stores all values that are loaded to memory with String keys indicating the config path (i.e. path.to.config.value) and Object values.

### Getting and setting values
Once you have your EasyConfig object you likely want to read and or write values to that config. In order to do this we have two functions we can use respectively:

* **getValue(String path):** Gets value from config map and returns value Object.
* **setValue(String path, Object value):** Sets value in config Map and returns void.

But, it is important to point out that this does not edit the actual config file in any way. It only gets and sets to the EasyConfig instance's Map. This means that using this method to set a value will not necessarily save the value to the config file, and just because we try to get a value doesn't mean it is loaded into memory. In order to edit and read from the actual configuration file there are three more functions we can use.


### Loading and unloading to memory
In order to load and unload values to and from the config file we have to use:

* **loadConfigurationIntoMemory(String path):** Reads value at path and loads into the Map and returns boolean indicating success.

* **unloadConfigurationFromMemory(String path):** Gets value at path from map and writes and saves it to the config and removes value from the Map and returns success.

In addition to these you can use **isLoadedToMemory(String path)** to figure out whether a value is loaded into memory or not.


It is also best to use unloadAllValues() when the plugin is disabling in order to save all changes made to the config.
