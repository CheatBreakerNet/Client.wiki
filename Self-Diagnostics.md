## Pre-Install
Launching Vanilla Minecraft 1.8.9 from the official Minecraft launcher prior to installing Offline CheatBreaker is recommended

## Launcher & Client logs

The launcher, 1.7.10 and 1.8.9 save their logs into the same log file which can be found here:

- Windows: `%appdata%\Offline CheatBreaker\logs\renderer.log`
- macOS: `~/Library/Logs/Offline CheatBreaker/renderer.log`
- Linux: `~/.config/Offline CheatBreaker/logs/renderer.log`

**(Note: Log saving requires the launcher to stay open or hidden)**

## Installation issues

Make sure that:

- You have at least 300MB available on your main system drive
- Make sure that the installer runs as admin/root - Unless you're using the Linux (Other) version

In addition, feel free to visit our [OS Compatibility](https://github.com/Offline-Cheatbreaker/Client/wiki/OS-Compatibility) page for specific notes for your operating system

## Login issues

**Before proceeding, make sure that you launched normal Minecraft (from the official Minecraft launcher) on your PC at least once**

### Mojang accounts

If you're unable to login, make sure that:

- You're using your **Mojang Email and Password** when logging in
- You didn't log in too many times in a short time period
- Your firewall isn't blocking the Offline CheatBreaker launcher

If you're unable to login, there's a chance that you're being rate limited by Mojang or that their authentication servers are offline.

Simply wait a bit and then try again.

### Microsoft accounts

If you're unable to login, make sure that:

- Your account's age is set to at least 18 years old or that you have a parent account linked
- Online multiplayer is enabled in your [Xbox privacy settings](https://account.xbox.com/en-us/Settings?activetab=main:privilegetab)
- Your account's country is set to a country that's supported by Xbox Live
- Your firewall isn't blocking the Offline CheatBreaker launcher

**(Note: Xbox Game Pass accounts aren't supported at the moment)**

## Launch error message

If you're getting a `There was an error trying to launch the client` message or a `There was an error trying to run the game` message, make sure that:

- You have at least 300MB available on your main system drive
- Your firewall isn't blocking the Offline CheatBreaker launcher
- You have a stable internet connection - Having an unstable connection may trigger that error message but keep downloading so simply ignore it
- Your system time and date are correct

## Crashes on launch

Crashes on start up can be caused by a couple of reasons:

- Usage of GPUs older than Intel HD Graphics 4000 (2012) - [Fix](https://github.com/Offline-CheatBreaker/Launcher/wiki/Temporary-fix-for-Intel-HD-Graphics-3000-(and-below))
- Usage of incompatible shaders - Any shaders that support Minecraft 1.9+ will crash Offline CheatBreaker 1.8.9 due to incompatible textures
- Previous 32-bit Java installations on Windows could set your minimum RAM allocation amount to `512MB` while CB requires it to be set to `1024MB` - [Fix](https://github.com/Offline-CheatBreaker/Launcher/wiki/Java-minimum-RAM-allocation)
- Any other reason - Feel free to create a new [Issue](https://github.com/Offline-CheatBreaker/Client/issues) if you're unable to resolve it by yourself

## Crashes while playing

Crashes while playing can be caused by a couple of reasons:

- You need to allocate more RAM in the launcher's settings page
- The server you're playing on has a faulty configuration
- Any other reason - Feel free to create a new [Issue](https://github.com/Offline-CheatBreaker/Client/issues) if you're unable to resolve it by yourself

## Lagspikes

If you're experiencing lagspikes, turning on the following settings may help you remove/reduce them:

- `Smooth FPS`
- `Smooth World`
- `Dynamic Updates`

Under `Video Settings` -> `Performance`

- `Lazy Chunk Loading`

Under the CheatBreaker `Performance` settings

## 1.8.9 specific issues

If Offline CheatBreaker 1.8.9 starts up with no sound, no crafting table icon and missing textures:

- Close it
- Launch normal Minecraft 1.8.9 (from the official Minecraft launcher)
- Close it

And you'll be able to play on Offline CheatBreaker 1.8.9 normally

Please note that the `Connected Textures` setting doesn’t work at the moment

## Cosmetics

If cosmetics don't show up, make sure that:

- You aren't playing on a cracked Minecraft server
- You have capes enabled under `Skin Customization/Multiplayer Settings` and under `Video Settings` -> `Details`
- You have Wings enabled in the CheatBreaker settings menu (right shift) - This setting is only available on 1.8.9
- Your firewall isn't blocking CB

## Surround Sound on Windows

If you have issues with surround sound not working try these steps:

- Create a `alsoft.ini` file in `%appdata%`
- Paste this into it:

```
[General]
hrtf=false
```

Then restart Offline CheatBreaker and surround sound should work

## Side Mouse Buttons

To be able to use your side mouse buttons on Offline CheatBreaker, you'll need to remap them to keyboard keys using the software that came with your mouse or with another app:

### Windows:
- Windows Mouse Manager
- [`reWASD`](https://www.rewasd.com/how-to-make-a-mouse-macro)
- [`X-Mouse Button Control`](https://www.highrez.co.uk/downloads/xmousebuttoncontrol.htm)

### macOS:
- [`Mac Mouse Fix`](https://mousefix.org)
- [`USB Overdrive`](https://www.usboverdrive.com)

### Linux
- [`Key Mapper`](https://github.com/sezanzeb/key-mapper)