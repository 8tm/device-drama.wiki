## Device-Drama Usage

Basic help:

```shell
$ device-drama       standard command
$ sudo device-drama  standard command with sudo (required to access additional information about disks)
$ device-drama -h    show help message and exit
```

Exporting plugins and using own folder with plugins:

```shell
$ device-drama
$ device-drama -e /path/to/folder/where/save/plugins/
$ device-drama -d /path/to/folder/with/own/plugins/device-drama_plugins/
```

Using colors:

```shell
$ device-drama -b        Use background
$ device-drama -c        Use colors  (required to install lolcat application - `apt install lolcat`)
$ device-drama -b -c     Use background and colors
$ device-drama -c -s     Set seed integer value for colors parameter
```
