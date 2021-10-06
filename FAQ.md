## Frequently Asked Questions

<br />

Q : Where is gallery mode and auto-play? <br />
> [Gallery mode](https://github.com/bunfan/beat-banger-public/wiki/Controls#level-select) and [Auto-play](https://github.com/bunfan/beat-banger-public/wiki/Secrets-and-Console-Commands#command-list)

<br />

Q : What was the main inspiration behind the idea of Beat Banger?<br />
> I thought the idea was fun

<br />

Q : What engine does the game run on?<br />
> The [Godot](https://godotengine.org/) Engine

<br />

Q : How do I make a mod for Beat Banger?<br />
> Read the [How To Mod](https://github.com/bunfan/beat-banger-modding-tool/wiki/Using-Beat-Banger-Modding-Tool-1.3-and-before.) page.

<br />

Q : Are there any plans for a mobile version?<br />
> There is a [Patreon](https://www.patreon.com/komdog/) goal of $4,200 USD per month. If reached, development of an Android port will begin.

<br />

Q : Any chances for port on consoles?<br />
> There is no plan for a console release.

<br />

Q : Where can I find the demo version of the game?
> Here : https://bunfan-games.itch.io/beat-banger-demo The password is demogang

<br />

Q : Where can I find the player created mods for the game?
> Within our [Discord Server](discord.gg/HHFAFUCv8e) is a channel for mod creation, discussion, and upload.

<br />

## Common Bug Fixes

<br />

Bug : My mods aren't showing up! ( 1.3 )
> The path to the `chart.cfg` file should appear as such, ![File browser of bb](https://i.imgur.com/SNhEJdh.png) 

If your mod is any deeper than one folder, it will not show up. Zips can not be opened by the engine, extract them. If this does not fix it, double check that your `meta` and `chart` configs have the correct label information and do not match other installed mods, more info can be found [here](https://github.com/bunfan/beat-banger-public/wiki/Chart-Formatting-1.3) and [here](https://github.com/bunfan/beat-banger-public/wiki/Chart-Formatting-2.0).

<br />

Bug : There's no audio.
<br />
> There is a feature to control audio in game, with the <kbd> - </kbd> / <kbd> _ </kbd> and <kbd> = </kbd> / <kbd> + </kbd> keys (these keys may vary depending the locale of your keyboard). 
> If that does not work, try a fresh install of BeatBanger. If the issue persists, the issue resides outside of BB, check your Windows audio mixer, output device, etc.

<br />

Bug : The mod screen scrolls too fast. :(
> This is a known issue and will be addressed soon. Until then it can be fixed by capping the frame rate of Godot/Beat Banger. This can be done by many means like DXtory or your GPU's control panel.

<br />

Bug : I can't get the console open or find it.
> Check [the command list](https://github.com/bunfan/beat-banger-public/wiki/Secrets-and-Console-Commands) for more info.