Not everything is always to our liking.

Sometimes we might want to change, remove, or add something so that a tool better suits our needs.

Device-Drama allows you to export plugins to a user-specified directory (you can do this as many times as you want).

For the exported directories and plugins, you can:
- Rename folders
- Rename plugins files (*.py)
- Delete folders or plugins
- Add your own plugins (more about this [here](https://github.com/8tm/device-drama/wiki/Plugins))

## Exporting plugins to your own directory

Let's assume you'd like to have your own collection of plugins in the folder `/home/${USER}/Documents/device-drama_plugins/`.

Device-Drama will export all plugins to this path if you provide it with the `-e`/`--export` parameter:

```shell
    device-drama -e /home/${USER}/Documents/device-drama_plugins/
```

You can also export plugins to multiple directories within a main directory and personalize each of those directories:

```shell
    device-drama -e /home/${USER}/Documents/device-drama_plugins/system_info/
    device-drama -e /home/${USER}/Documents/device-drama_plugins/hardware_info/
    device-drama -e /home/${USER}/Documents/device-drama_plugins/disks_info/
    device-drama -e /home/${USER}/Documents/device-drama_plugins/my_plugins/
```

## Importing plugins from your own directory

Device-Drama can import plugins from a directory using the `-d`/`--dir` parameter, for example:

```shell
    device-drama -d /home/${USER}/Documents/device-drama_plugins/disk_info/
```

## Structure of exported directories and plugins

If you export plugins to a path like `/home/${USER}/Documents/device-drama_plugins/disk_info/`, when listing the contents of the directory, you'll see subdirectories like:

```
drwxr-xr-x 2 username username 4,0K 09-16 14:33 01_main_hardware
drwxr-xr-x 2 username username 4,0K 09-16 14:33 02_disks
drwxr-xr-x 2 username username 4,0K 09-16 14:33 03_monitors
drwxr-xr-x 2 username username 4,0K 09-16 14:33 04_operating_system
drwxr-xr-x 2 username username 4,0K 09-16 14:33 05_Applications
```

Each of these directories is treated as a separate plugin group.

Each of these directories contains at least one `.py` file, which is an individual plugin.


### Folder and file names

Each of these folders or files has a name consisting of a number and a name, for instance:

The `04_operating_system` folder is divided into `04` and `operating_system`.
`04` is used to enforce a change in the sorting order of the folders.
`operating_system` is used for the display of the plugin group's title bar.

The file `01_mobo_info.py` located in the `01_main_hardware` folder is treated differently.
`01` is also used to enforce a change but in the sorting order of the plugins.
`mobo_info`, on the other hand, is an arbitrary string and serves a descriptive role here.

For example, you can rename the `04_operating_system` folder to `00_debian_info` and the `01_mobo_info.py` plugin to `09_mainboard_information.py`, thereby changing the display order of not only sections but also information within sections.

![renamed.png](https://github.com/8tm/device-drama/wiki/images/personalization/renamed.png)

### An alternative to the Linux df and fdisk commands (a slight mix)

You can personalize Device-Drama to display only disk information.

How to achieve this? Simply delete all folders except `04_disks` and run Device-Drama:

![disks_info.png](https://github.com/8tm/device-drama/wiki/images/personalization/disks_info.png)

Have fun with personalizing the Device-Drama.
