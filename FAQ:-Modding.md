**This page is an ongoing project**

## BBMT FAQ

<br />

Q: How do I install mods?
> If necessary unzip any files, and place the folder within the mods folder. Make sure the configs are only one folder deep. See the [general FAQ](https://github.com/bunfan/beat-banger-public/wiki/FAQ#common-bug-fixes) for more info.

<br />

Q: Can I reopen a project after closing it with BBMT?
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



