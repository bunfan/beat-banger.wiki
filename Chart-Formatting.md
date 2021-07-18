This is the format for the Beat Banger chart in version 1.3.

## Parameters
Initialization Parameters
```
name : The name of the level that will be displayed on the score screen
songpath : The filename of the song located in the `/songs/` folder
loop_speed : The speed it takes for the animation to run a full 6 frame loop
```
Audio Parameters
```
music_volume : Controls the volume of the music in decibels
sfx_volume : Controls the volume of the sound effects in decibels
voice_volume : Controls the volume of the character voice clips in decibels
```
Note Control Parameters
```
bpm : The beats per minute of the previously selected song used to control note speed
note_offset : A manual offset to allow for making notes appear delayed or earlier
bar_position : The y-position of the bar that the notes travel on
```
Chart Parameters
```
no_spawn : Array containing the beats where notes stop spawning
half_spawn : Array containing the beats where half notes spawn
quarter_spawn : Array containing the beats where quarter notes notes spawn
eighth_spawn : Array containing the beats where eighth notes spawn
``` 
Transitions
```
initial_data : The assets to be pulled, loaded, and displayed as soon as the level start
transitions : This contains all the assets to load on each transition
last_transition : This is the same as initial data but for the last transition / end of the level
```
Post Parameters
```
last_beat : An array with a single value containing the INTERGER with the last beat of the song
post_song_delay : The amount in seconds to wait before the level fades out and goes to the score screen
```
Other
```
screen_flash : A boolean toggle which determines whether on not the screen will flash white on each transition
game_over_sound : The sound that plays when a player get a "Game Over"
```
## Example
```ini
[EASY]

name = "Judy"
song_path = "128_judy_song_new.ogg"
loop_speed = 1
music_volume = 0
sfx_volume = 0
voice_volume = -6
bpm = 128.0
note_offset = 0.03
bar_position = 750
no_spawn = [0]
half_spawn=[0, 12, 28, 44, 64, 80, 96, 112]
quarter_spawn=[ 8, 24, 40, 56, 72, 88, 104, 120, 192, 258, 262, 274, 278, 290, 294 ]
eighth_spawn=[ 188, 256, 260, 272, 276, 288, 292, 312 ]
initial_data = {
    "note_type": 1,
    "animation": "loop0.png",
    "sound_fx": "squish.ogg",
    "looping": true,
    "background": ["pattern1.png", {"static": false}],
    "voice_bank": {}
}
screen_flash = true
game_over_sound = "game_over.ogg"
transitions = {
    64:{
        "animation": "loop1.png",
        "sound_fx": "squish.ogg",
        "effects": "panty_rip.png",
        "looping": false,
        "background": ["pattern1.png", {"static": false}],
        "transition_sound": "break.ogg",
        "voice_bank": {
            "name":"closed_moans",
            "interval": 8
        }
    },
    128:{
        "animation": "loop2.png",
        "sound_fx": "squish.ogg",
        "effects": "shirt_rip.png",
        "looping": false,
        "background": ["pattern1.png", {"static": false}],
        "transition_sound": "break.ogg",
        "voice_bank": {
            "name":"open_moans_long",
            "interval": 8
        }
    },
    192:{
        "animation": "loop3.png",
        "sound_fx": "slap.ogg",
        "effects": "bra_rip.png",
        "looping": false,
        "background": ["pattern1.png", {"static": false}],
        "transition_sound": "break.ogg",
        "voice_bank": {
            "name":"open_moans",
            "interval": 4
        }
    },
    256:{
        "animation": "loop5.png",
        "sound_fx": "slap.ogg",
        "effects": "",
        "looping": false,
        "background": ["pattern1.png", {"static": false}],
        "transition_sound": "break.ogg",
        "voice_bank": {
            "name":"open_moans",
            "interval": 4
        }
    },
}
last_transition = {
        "animation": "cum.png",
        "effects": "cumfx.png",
        "looping": true,
        "background": ["pattern1.png", {"static": false}],
        "transition_sound": "break.ogg",
        "climax_sound": "climax.ogg"
}
last_beat = [320]
post_song_delay = 5.0
```
