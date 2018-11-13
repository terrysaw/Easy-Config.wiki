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


## BackupComponent
This component allows you to back up your config file. It is a much more simple component than LiveEditCommandComponent and it's constructor will look like this:

`BackupComponent backup = new BackupComponent(config);`

The constructor paramaters are:

* **EasyConfig config:** This is the EasyConfig object which this component becomes binded to and sets what config file this backup will work with.

In order to backup our config file we only need to call the backup() function which can take a boolean that indicates whether backup file should be saved with the date of backup in the file name.

```
BackupComponent backup = new BackupComponent(config);

backup.backup(); //Creates backup file nameOfConfig-backup.yml
backup.backup(true); //Creates backup file nameOfConfig-backup-6-4-1776.yml
```

You can also clean up config files before a LocalDate object using cleanUpBeforeDate(date).

## BackupRunnableComponent
This component gives you a BukkitRunnable which can be scheduled with Bukkit schedulers to automatically backup regularly.

```
BackupRunnableComponent backupRunnableComponent = new BackupRunnableComponent(config, backup);
```

The constructor paramaters are:

* **EasyConfig config:** This is the EasyConfig object which this component becomes binded to and sets what config file this component will work with.
* **BackupComponent backup:** The backup component necessary for the runnable.

Now you simply call getRunnable():

```
BukkitRunnable backupRunnable = backupRunnableComponent.getRunnable(func, date);
```

The parameters for this function are:

* **Runnable callback:** Function callback called every time runnable is executed. Can be null if not necessary.
* **Boolean date:** Boolean determines whether backup files use date or not.

Once you have this BukkitRunnable you can [use](https://bukkit.gamepedia.com/Scheduler_Programming) it like any other BukkitRunnable.