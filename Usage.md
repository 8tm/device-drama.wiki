# Usage

## Basic usage:

```shell
$ device-drama         # Display information in clean mode
$ sudo device-drama    # Display information in clean mode as root (to get additional information about disks)
$ device-drama -h      # show help information and exit
```

## Export/Import plugins to/from own folder:

```shell
$ device-drama -e /path/to/folder/    # Export default plugins to folder in path /path/to/folder/
$ device-drama -d /path/to/folder/    # Import plugins from folder in path /path/to/folder/
```

## Using colors:

```shell
$ device-drama -b          # Display information with background
$ device-drama -c          # Display information with rainbow colors
$ device-drama -b -c       # Display information with background and rainbow colors
$ device-drama -c -s 70    # Display information with rainbow colors and set seed integer value for colors parameter
```

## Mix example

Description: Run Device-Drama as root to get additional information about disks, display information with background, 
rainbow colors and set seed for rainbow colors to 70, display information from own plugins located in /path/to/folder/:

```shell
$ sudo device-drama -b -c -s 72 -d /path/to/folder/
```
