**This page is an ongoing project**

## Beat Banger Modding FAQ

<br />

Q: How do I install mods?
> If necessary, unzip any files, and place the folder within the mods folder. Make sure the configs are only one folder deep. See [below](https://github.com/bunfan/beat-banger-public/wiki/FAQ:-Modding#common-mod-issues) for more info.

<br />

Q: What's wrong with a mod/why is it not working?
> Without any specifics, it will be hard to help. After playing the troublesome mod, go to the main menu, and type `viewlog` in the console. This will bring up the games log text file. Look for the line where you loaded the level and check what errors occurred. It will tell you at what line the errors occurred and what the game expects to find. 

<br />

Q: Can I reopen a BBMT project?
> No, you cannot, _yet_. However, you can import any mod into [Beat Wrangler](https://jtvjan.nl/tools/beatwrangler.html#start) to continue editing.

<br />

Q: What is the bare minimum I need to use BBMT?
> The only required assets needed to start charting with BBMT is one `anim` .png and one song .ogg

<br />

## BBMT Common Issues

<br />

Issue : Play/Pause doesn't do anything/I can't chart notes/It loops once and stops.
> BBMT creates its own timeline with the `.ogg` song file provided. If there's an issue with the `.ogg`, then BBMT cannot play it and instead plays the `last_transition` loop before stopping entirely. To fix this, use a different tool to create your `.ogg` song file, preferably a reputable one such as Audacity, Audition or even [Beat Wrangler](https://jtvjan.nl/tools/beatwrangler.html#start).

<br />

Issue: The beats don't line up/The notes don't hit where I want them to.
> There are a few potential problems and fixes:
* If the animations "slap" is out of sync with the beat hit, it's a problem with the art. See [animation formatting](https://github.com/bunfan/beat-banger-public/wiki/Animation-Formatting#the-animation).
* If the beats don't match with the song (but uniformly), its a problem with the offset. See [note formatting](https://github.com/bunfan/beat-banger-public/wiki/Chart-Formatting-1.3#parameters).
* If the beats are synced with the song at first but eventually desyncs, the BPM input into BBMT is incorrect or the songs BPM is variable. Variable BPM will be implemented into release 2.0.

## Common Mod Issues

<br />

Bug: My mod ends too early/on the wrong transition.
> Make sure you check the `chart.cfg` for the updated `last_beat` transistion. In 1.2x, it was coded as `lastBeat`, but for 1.3, it's `last_beat`. See [formatting](https://github.com/bunfan/beat-banger-public/wiki/Chart-Formatting-1.3) for more info. If the issue persists, you may have missed a `,` or have invalid code in your chart somewhere. Check the [log](https://github.com/bunfan/beat-banger-public/wiki/Controls,-Console-Commands,-and-Secrets#command-list) for more info.

<br />

Bug : My mods aren't showing up! ( 1.3 )
> The path to the `chart.cfg` file should appear as such, ![File browser of bb](https://i.imgur.com/SNhEJdh.png) 

If your mod is any deeper than one folder, it will not show up. Zips can not be opened by the engine, extract them. If this does not fix it, double check that your `meta` and `chart` configs have the correct label information and do not match other installed mods, see below.
<br />

<br />

Issue: My mods have all the same name.
> Edit the `meta` configs. If they don't have one, give them one. See above and below.

<br />

`meta.cfg`

<br />

```
[META]

mod_title=" "
mod_creator=" "
mod_artist=" "
song_artist=" "
song_title=" "
length=" "
```

<br />

Bug : There's no audio.
<br />
> There is a feature to control audio in game, with the <kbd> - </kbd> / <kbd> _ </kbd> and <kbd> = </kbd> / <kbd> + </kbd> keys (these keys may vary depending the locale of your keyboard). Make sure to check if the issue resides outside of BB, check your OS audio mixer, output device, etc. 

**If can turn the volume down and not up, this is a bug with keyboard locales. If possible, emulate a US ANSI keyboard with your OS and use those <kbd> - </kbd> and <kbd> + </kbd> keys. If all else fails, open the `console` in BeatBanger and enter `logdir`. Step back one folder and edit `userdata` file with the volume being an interger between 0-5**.

<br />

Bug : The mod screen scrolls too fast. :(
> This is a known issue and will be addressed soon. Until then it can be fixed by capping the frame rate of Godot/Beat Banger. This can be done by many means like DXtory or your GPU's control panel.

<br />


Bug : The cum scene is broken in gallery!
<br />
> This is another bug with mods coming from 1.2 to 1.3. To have a working ending cum scene, you need to code the last transition as `last_transition` rather than a normal transition with a beat number. Both of these work in game, but the gallery needs `last_transition` to correctly display it. Formatting can be found [here](https://github.com/bunfan/beat-banger-public/wiki/Chart-Formatting-1.3#transition-structure).