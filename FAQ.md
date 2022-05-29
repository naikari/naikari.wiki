# Installing and Troubleshooting

## How can I live on the bleeding edge?
You can grab nightly releases on the [nightly release](https://github.com/naikari/naikari/releases/tag/nightly) page, which is automatically rebuilt at roughly UTC 09:00 every day. Note that this build is likely to contain some bugs and save files may break in between nightlies.

## The game does nothing when I try to run it!

If you are running on Linux, you may be missing some dependencies. You can find the list of dependencies on the [Compiling on Linux](https://github.com/naikari/naikari/wiki/Compiling-on-Linux) page. You can use your distribution's package manager to install the dependencies.

If problems persist and you're on Linux or MacOS, start Naikari from a terminal and open a new issue, including Naikari's output.

On Windows, please do the same, but attach the files "stdout.txt" and "stderr.txt", which should be found in `%appdata%\naikari\logs`.

## I see a warning message and can’t run Naikari on MacOS!

As Naikari is not digitally signed and notarized, or on the Mac App Store you will receive this error.

Please refer to the following [Apple Support Article (HT202491)](https://support.apple.com/en-ca/HT202491) to allow you to run Naikari.

## Sound doesn't work on Windows.
Some Windows sound drivers don't provide OpenAL. If you have no sound, download and install OpenAL from [here](https://www.openal.org/downloads/).

## My GPU is too old for Naikari or doesn't render Naikari properly.

While not ideal, you can run Naikari in software mode if absolutely necessary by setting the `LIBGL_ALWAYS_SOFTWARE` environment variable to `true`. For example, if you are on Linux and built the game from source, you might do the following:

```sh
LIBGL_ALWAYS_SOFTWARE=true ./naikari.sh
```

## Naikari doesn't run under Wayland.

SDL doesn't use its Wayland video driver by default, but Naikari requires the Wayland video driver when run in a Wayland environment. required to work on Wayland, by default. The reason for this is a bit complicated, but explained in the commit that reverted the change that would have made the Wayland video driver the default ([libsdl-org/SDL@254fcc9](https://github.com/libsdl-org/SDL/commit/254fcc90eb22bb159ab365ad956222a9c5632841)).

For now, if Naikari will not start up for you because you are using Wayland, you can fix the problem by setting the `SDL_VIDEODRIVER` environment variable to `wayland`, e.g.:

```sh
SDL_VIDEODRIVER=wayland ./naikari-0.1.0.AppImage
```

This should work, but colors may be distorted depending on your system; you can correct this by adjusting gamma in the Options menu if it occurs.

# General

## Why was Naikari forked from Naev?

In short, the reason for the fork is irreconcilable disagreements with Naev's lead developer over the direction the project should go and what kind of game it should be. Naikari is simply us continuing the same work we were doing for Naev previously.

## How does Naikari differ from Naev?

That's a difficult question to answer because Naikari doesn't define itself in relation to the current Naev project. Naikari's only relation to Naev is past versions. In fact, Naikari is so different from current Naev versions that there are significant API incompatibilities between the two, and Naev changes can only rarely be cherry-picked into Naikari without dealing with conflicts and/or causing problems. Overall, it would be much easier to list the similarities between the latest Naev and Naikari than it would be to list the differences.

When we first launched this project, we noted some significant changes made compared to the version of Naev that Naikari was initially based on (which was roughly version 0.8, albeit slightly before then). You can read that list on the version 0.1.0 release page:

https://github.com/naikari/naikari/releases/tag/v0.1.0

However, Naev has changed so much from what it was in version 0.8 that this comparison isn't very useful for the purpose of answering how the two projects are different *now*. In particular, this comparison ignores changes made to the Naev project after we forked which we deliberately chose not to include, such as the stealth system and the visual novel interface. Far more useful would be to note how Naikari's development approach differs from Naev's.

Naev self-identifies not as a sandbox game, but as an RPG. Historically it's never really played like an RPG and has always played like a sandbox game (much like the game it was originally based on, Escape Velocity), but more recent versions of Naev have been giving a lot of attention to adding RPG elements, in addition to elements from stealth games, visual novels, and even adventure games.

Naikari, on the other hand, is focused on being a solid space trading and mercenary sandbox game. We view the recent additions to Naev to be at best unnecessary, and at worst a form of feature creep which is detrimental to the sandbox gameplay experience. Flashy new features may sound nice on paper, but what is far more important than flashy new features is a cohesive, well-balanced, accessible, and well-designed game.

## Will there be multiplayer?
In short, no. Naikari is designed in such a way that the rate of passage of time is routinely adjusted as a part of its normal gameplay. This makes any sort of multiplayer impractical without completely redesigning the game. Endless Sky, whose design is somewhat similar to Naikari's, is likely more suited to being turned into a multiplayer game than Naikari ever will be.

That said, if someone wants to implement it, we are not opposed to accepting a contribution adding either a sort of cooperative gameplay with additional players piloting escort ships, or a sort of deathmatch gameplay mode. These sorts of minor multiplayer additions would be feasible.

## Will the game ever be done in 3D?
Naev, which is upstream of Naikari, has been working on supporting rendering ships as 3-D models. Supposedly the 3-D model rendering works, although sprites are still being used. We are willing to accept contributions toward fixing remaining problems and pulling improvements to the 3-D code from upstream, but have no plans to directly work on the problem at this time due to limited resources and other tasks being a higher priority.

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
And a slightly more complex set:

```
player.pilot():setInvincible() -- Makes you invulnerable until you next reload.
player.pilot():setInvincible(false) -- Makes you vulnerable again.
```

For (much) more, see the full [Lua API][lua-api] documentation.

# Development
## How can I translate Naikari to my language?
Naikari uses gettext for translation. The translation files are found in the `po` subdirectory.

[lua-api]: <https://naikari.github.io/lua> "Naikari Lua API"