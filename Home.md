# Welcome to the Ducky wiki!


## What is Ducky?

Ducky is a BASIC-like programming language originally inspired by [Duckyscript](https://github.com/hak5darren/USB-Rubber-Ducky/wiki/Duckyscript), the USB Rubber Ducky's scripting language.

## Devices that support Ducky?

Supported Mp3 Players via [Rockbox](https://www.rockbox.org/). 

You'll have to roll your own Rockbox build to run ducky from your mp3 player.

We won't go into detail on how to build Rockbox, so please see the [Rockbox development guide](https://www.rockbox.org/wiki/DevelopmentGuide) and the [How to compile guide](https://www.rockbox.org/wiki/HowToCompile) via rockbox wiki.

Afterwards from your Rockbox source directory run:

`git branch ducky`

`git checkout ducky`

`git fetch http://gerrit.rockbox.org/rockbox refs/changes/12/1212/33`

`git checkout FETCH_HEAD`

And compile Rockbox for your target.

## Ducky Resources

Hak5's [Payloads](https://github.com/hak5darren/USB-Rubber-Ducky/wiki/Payloads)

Script to Copy [binary files to windows](https://github.com/hak5darren/USB-Rubber-Ducky/wiki/Payload---reverse-shell)

Big resource here on [GitHub](https://github.com/topics/ducky-payloads)