## Sprite Sheets

Beat Banger stages are composed of, what the game refers to as, `anims`.  These `anims` are sprite sheets of simple 6 frame compositions. Beat Banger takes the 6 frames and displays them 1 by 1 (_starting in the top left and ending in the bottom right_) to create an animation. Here is an example of an `anim` separated for each frame.

![1800x1600 example sprite](https://i.imgur.com/2ydID8u.png)

**This ratio is the most important thing here, whereas the resolution has a small amount of leeway.**


When the engine loads a sprite sheet, and in doing so, a frame, the anchor point will always be the center of the frame. This is why having the correct resolution is important. Too big of a resolution will make a zoomed in and off screen animation, too small will have empty areas around it. The only exception to this resolution rule in the base game version 1.3 is the `fx` folder inside `anims` which follows the same frame resolution and ratio, but in a composition of 24 frames, not 6, making it a recommended minimum of `3600 x 3200`. You can find tools that will help with the creation of sprite sheets in the last paragraph of this page.



## The Animation

When a note is input into beat banger, a sprite sheet is played, beginning with the first frame. This first frame should convey the “beat” within your animation, in other words, a full complete motion. Within frames two to five, the goal is to return to a neutral position and emphasize the motion you desire. Frame six will the last frame seen before a new beat/loop and as such, should loop well into frame 1. Here is an example.

![Bunny and Dog examples](https://i.imgur.com/Y7OD4R5.png)

Frame two through five can be used to convey time within an animation. Some `anims` return very quickly to a neutral position and share similar frames, _see example on the right_. Others have each frame be unique to give a longer perceived animation, _see example on the left_. If you want to change the speed of which BeatBanger plays your animation, see `loop_speed` in [Chart Formatting](https://github.com/bunfan/beat-banger-public/wiki/Chart-Formatting)

It is recommended you create your artwork for `anims` in your desired program and then import them into a tool made for Beat Banger. Tools such as [GlueIT](https://github.com/Kavex/GlueIT) and [Beat Wranger](https://jtvjan.nl/tools/beatwrangler.html#start) can both stitch together images compatible for Beat Banger. GlueIt also supports up to 24 frames, and can be used for the `fx` inside folder `anims`.
