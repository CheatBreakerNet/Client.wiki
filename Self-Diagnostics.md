## Launcher & Client logs

The launcher, 1.7.10 and 1.8.9 save their logs into the same log file which can be accessed by using the `SHOW LOGS` button on the `ABOUT` page in the launcher

**(Note: Log saving requires the launcher to stay open or hidden)**

## Installation issues

Make sure that you have at least 300MB available on your main system drive

In addition, feel free to visit our [OS Compatibility](https://github.com/Offline-Cheatbreaker/Client/wiki/OS-Compatibility) page for specific notes for your operating system

## Login issues

If you're unable to login, make sure that:

- Online multiplayer is enabled in your [Xbox privacy settings](https://account.xbox.com/en-us/Settings?activetab=main:privilegetab)
- Your firewall isn't blocking the Offline CheatBreaker launcher

## Launching issues

If you're getting a `There was an error trying to launch the client` message or clicking the launch button doesn't do anything, make sure that:

- You have at least 300MB available on your main system drive
- (Windows only) Your network connection is configured as a `Home/Private network` and not a `Public network`
- Your firewall isn't blocking the Offline CheatBreaker launcher
- You have a stable internet connection
- Your system time and date are configured correctly

## Java minimum RAM allocation
32-bit Java installations on Windows could set your minimum RAM allocation to `512MB` while CB requires it to be set to `1024MB`

**Follow this guide to change your minimum Java RAM allocation:**

1. From the Desktop, right-click `This PC` and click on `Properties`
2. Click on the `Advanced System Settings` link in the left column
3. In the `System Properties` window click on the `Environment Variables` button
4. Find the `_JAVA_OPTIONS` variable
5. Search for `512` in its field and replace it with `1024`
6. Save and start CB

## Crashes on launch

Crashes on startup can be caused due to usage of incompatible shaders (Any shaders that support Minecraft 1.9+ will crash Offline CheatBreaker 1.8.9 due to incompatible textures)

## Crashes while playing

Crashes while playing can be caused by a couple of reasons:

- You need to allocate more RAM in the launcher's `SETTINGS` page
- The server you're playing on has a faulty configuration

## Lagspikes

If you're experiencing lagspikes, turning on the following settings may help you remove/reduce them:

- `Smooth FPS`
- `Smooth World`
- `Dynamic Updates`

Under `Video Settings` -> `Performance`

- `Lazy Chunk Loading`

Under the CheatBreaker `Performance` settings

## 1.7.10 specific issue

If you're using **Intel integrated graphics** and getting a glitched in game UI which also shows up on **Vanilla 1.7.10**, downgrade your graphics drivers to a version from early-mid 2021

Version [27.20.100.9466](https://www.intel.com/content/www/us/en/download/19344/30381/intel-graphics-windows-dch-drivers.html) has been tested & verified to be working properly by multiple users (This driver version supports Intel 6th-11th gen CPUs)

## 1.8.9 specific issues

- The `Connected Textures` setting doesn’t work at the moment
- Server quick connect and `Connect with CheatBreaker` don’t work at the moment

## Cosmetics

If cosmetics don't show up, make sure that:

- You aren't playing on a cracked Minecraft server
- You have capes enabled under `Skin Customization/Multiplayer Settings` and under `Video Settings` -> `Details`
- You have Wings enabled in the CheatBreaker settings menu (right shift) - This setting is only available on 1.8.9
- Your firewall isn't blocking CB

## Side Mouse Buttons

To be able to use your side mouse buttons on Offline CheatBreaker, you'll need to remap them to keyboard keys using the software that came with your mouse or with another app:

### Windows:
- `Windows Mouse Manager`
- [`X-Mouse Button Control`](https://www.highrez.co.uk/downloads/xmousebuttoncontrol.htm)

### macOS:
- [`Mac Mouse Fix`](https://mousefix.org)
- [`USB Overdrive`](https://www.usboverdrive.com)

### Linux
- [`Key Mapper`](https://github.com/sezanzeb/key-mapper)

## Borderless Fullscreen
Since Offline CheatBreaker doesn’t have custom fullscreen options at the moment, Windows players who want to be able to tab out of the game without disabling fullscreen will need to use a third party app, like  
[`Borderless Gaming`](/Codeusa/Borderless-Gaming/releases)

## Surround Sound on Windows

If you have issues with surround sound not working try these steps:

- Create a `alsoft.ini` file in `%appdata%`
- Paste this into it:

```
[General]
hrtf=false
```

Then restart Offline CheatBreaker and surround sound should work