# Installing and Troubleshooting

## How can I live on the bleeding edge?
You can grab nightly releases on the [nightly release](https://github.com/naikari/naikari/releases/tag/nightly) page, which is automatically rebuilt at roughly UTC 0:00 every day. Note that this build is likely to contain some bugs and save files may break in between nightlies.

## The game does nothing when I try to run it!

If you are running on Linux, you may be missing some dependencies. You can find the list of dependencies on the [Compiling on Linux](https://github.com/naikari/naikari/wiki/Compiling-on-Linux) page. You can use your distribution's package manager to install the dependencies.

If problems persist and you're on Linux or MacOS, start Naikari from a terminal and open a new issue, including Naikari's output.

On Windows, please do the same, but attach the files "stdout.txt" and "stderr.txt", which should be found in `%appdata%\naikari\logs`.

## I see a warning message and can’t run Naikari on MacOS!

As Naikari is not digitally signed and notarized, or on the Mac App Store you will receive this error.

Please refer to the following [Apple Support Article (HT202491)](https://support.apple.com/en-ca/HT202491) to allow you to run Naikari.

## Sound doesn't work on Windows.
Some Windows sound drivers don't provide OpenAL. If you have no sound, download and install OpenAL from [here](https://www.openal.org/downloads/).
If you're running through Steam, It will be installed for you.

## When I accelerate or fire certain weapons, Naikari crashes. (Windows)
The software implementation of OpenGL on Windows supports multi-texturing incorrectly, and when interpolation starts, Naikari will crash.

To remedy this, you can install the official drivers for your graphics hardware, or you can disable interpolation and engine glow in the video tab of the options menu.

## My GPU is too old for Naikari or doesn't render Naikari properly.

While not ideal, you can run Naikari in software mode if absolutely necessary by setting the `LIBGL_ALWAYS_SOFTWARE` environment variable to `true`. For example, if you are on Linux and built the game from source, you might do the following:

```sh
LIBGL_ALWAYS_SOFTWARE=true ./naikari.sh
```

# General
## Will there be multiplayer?
In short, no. Naikari is designed in such a way that the rate of passage of time is routinely adjusted as a part of its normal gameplay. This makes any sort of multiplayer impractical without completely redesigning the game. Endless Sky, whose design is somewhat similar to Naikari's, is likely more suited to being turned into a multiplayer game than Naikari ever will be.

That said, if someone wants to implement it, we are not opposed to accepting a contribution adding either a sort of cooperative gameplay with additional players piloting escort ships, or a sort of deathmatch gameplay mode. These sorts of minor multiplayer additions would be feasible.

## Will the game ever be done in 3D?
Naev, which is upstream of Naikari, currently has use of 3-D models planned for the future, though little progress on that has been made on that over the years. Naikari will pull in use of 3-D model usage from Naev if and when it is finished upstream, so if you wish to work toward this, we recommend you contribute to the Naev project's effort to that end.

## Where is the source?
The source is hosted on GitHub. You can view the source online, or download nightly builds with the Git Version Control System. On the wiki, we have step by step instructions for getting Naikari code from the Git repository.

## Launch Options

These are all known launch options for Naikari when run from the commandline:

| Launch Option      | Description of Usage                                                 |
|--------------------|----------------------------------------------------------------------|
| -f, --fullscreen   | activate fullscreen                                                  |
| -F n, --fps n      | limit frames per second to n                                         |
| -V, --vsync        | enable vsync                                                         |
| -W n               | set width to n                                                       |
| -H n               | set height to n                                                      |
| -j n, --joystick n | use joystick n                                                       |
| -J s, --Joystick s | use joystick whose name contains s                                   |
| -M, --mute         | disables sound                                                       |
| -S, --sound        | forces sound                                                         |
| -m f, --mvol f     | sets the music volume to f                                           |
| -s f, --svol f     | sets the sound volume to f                                           |
| -G, --generate     | regenerates the nebula (slow)                                        |
| -d, --datapath     | specifies a custom path for all user data (saves, screenshots, etc.) |
| -X, --scale        | defines the scale factor                                             |
| -h, --help         | display this message and exit                                        |
| -v, --version      | print the version and exit                                           |


## Where are saves and screenshots stored?

| OS |Path |
| --- | --- |
| Windows | %APPDATA%\naikari\ |
| macOS | ~/Library/Application Support/naikari/ |
| Linux | ~/.local/share/naikari/ |

Saves and screenshots can be found in the saves and screenshots directories, respectively.

## Where is conf.lua stored?

| OS | Path |
| --- | --- |
| Windows | %APPDATA%\naikari\conf.lua |
| macOS | ~/Library/Preferences/naikari/conf.lua |
| Linux | ~/.config/naikari/conf.lua |


# Gameplay
## How do I save?
Every time you land on a planet the game automatically saves. There's no need to actively save.

## Are there any cheats?
Not as such. However, the Lua console (accessible with F2) allows you to modify _many_ things, including adding credits, refuelling, and adding outfits.

Two simple examples:

```
player.pay(1000) -- This will give you 1000 credits.
player.refuel() -- This will fully refuel your ship.
```
... And a slightly more complex set:

```
player.pilot():setInvincible() -- Makes you invulnerable until you next reload.
player.pilot():setInvincible(false) -- Makes you vulnerable again.
```

For (much) more, see the full [Lua API][lua-api] documentation.

# Development
## How can I translate Naikari to my language?
Naikari uses gettext for translation. The translation files are found in the `po` subdirectory.

[lua-api]: <https://naikari.github.io/lua> "Naikari Lua API"