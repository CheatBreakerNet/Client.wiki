## Launcher & Client logs

The launcher, 1.7.10 and 1.8.9 save their logs into the same log file which can be found here:

- Windows: `%appdata%\Offline CheatBreaker\logs\renderer.log`
- macOS: `~/Library/Logs/Offline CheatBreaker/renderer.log`
- Linux: `~/.config/Offline CheatBreaker/logs/renderer.log`

**(Note: Log saving requires the launcher to stay open or hidden)**

## Installation issues

Make sure that you have at least 300MB available on your main system drive

In addition, feel free to visit our [OS Compatibility](https://github.com/Offline-Cheatbreaker/Client/wiki/OS-Compatibility) page for specific notes for your operating system

## Login issues

### Mojang accounts

If you're unable to login, make sure that:

- Your account isn't required to migrate to a Microsoft Account
- You're using your **Mojang Email and Password** when logging in
- You didn't log in too many times in a short time period
- Your firewall isn't blocking the Offline CheatBreaker launcher

If you're unable to login, there's a chance that you're being rate limited by Mojang or that their authentication servers are offline.

Simply wait a bit and then try again.

### Microsoft accounts

If you're unable to login, make sure that:

- Online multiplayer is enabled in your [Xbox privacy settings](https://account.xbox.com/en-us/Settings?activetab=main:privilegetab)
- Your firewall isn't blocking the Offline CheatBreaker launcher

## Launch error message

If you're getting a `There was an error trying to launch the client` message, make sure that:

- You have at least 300MB available on your main system drive
- Your firewall isn't blocking the Offline CheatBreaker launcher
- You have a stable internet connection
- Your system time and date are configured correctly

## Crashes on launch

Crashes on start up can be caused by a couple of reasons:

- Usage of incompatible shaders - Any shaders that support Minecraft 1.9+ will crash Offline CheatBreaker 1.8.9 due to incompatible textures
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

- The `Connected Textures` setting doesn’t work at the moment
- Server quick connect and `Connect with CheatBreaker` don’t work at the moment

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