# Components
In order to add more functionality to an EasyConfig object we can use Components.

## LiveEditCommandComponent
This component allows you to implement a series of commands that enable a server admin to edit elements in your plugins configuration in game without reloading the server/plugin. Your constructor is probably going to look a bit like this:


`LiveEditCommandComponent command = new LiveEditCommandComponent(config, "editconfig");`

The constructor paramaters are:

* **EasyConfig config:** This is the EasyConfig object which this component becomes binded to and sets what config file this comamnd will work with.
* **String command:** This is the command used by the component it will need to match the name of the command in your plugin.yml.

After this you will need to add which commands the component uses:

* **SET:** Sets values in memory.
* **GET:** Get's value from memory.
* **LIST:** Lists values in memory.
* **LOAD:** Loads value from file into memory.
* **UNLOAD:** Unloads value from memory into file.
* **BACKUP:** Backs up config file.
* **REVERT:** Reverts from current config file to backup config file if exists.

And register the command.

```
LiveEditCommandComponent command = new LiveEditCommandComponent(config, "editconfig");

command.addCommands(
        LiveEditCommandComponent.ConfigCommand.GET,
        LiveEditCommandComponent.ConfigCommand.SET,
        LiveEditCommandComponent.ConfigCommand.LIST);

getCommand("editconfig").setExecutor(command);
```

Now you should be able to type something like: /editconfig get config.path to get a value or whatever other commands you used.