     THIS PAGE IS A WORK IN PROGRESS! INFORMATION HERE MAY NOT BE 100% ACCURATE
# Meta Structure
The meta is used to label and index the level.
```ini
index = # This value, 0 onward, is the sorting order for items in the campaign
name = # This is the shown label of the mod, rather than using the folder name
song_path = # This is the path of the desired ogg song
```
# Notes structure
Beat Banger no longer generate notes from the last event note automatically. Each and every note has its own bracket. Every note bracket should be within the same row in the the config. `Anim` speed is now independent from which note is input, and now has its own value instead.
```ini
Default Keyboard Controls hold these `Note Values`
`Z = 0` `X = 1` `C = 2` `V = 3`
```

### Beats

```ini
notes=[ # Within a larger set of brackets, should be every single beat event ]
Example beat event [ A, B, C ]
Value A: This is the beat you want a note on. 
Value B: This is the Note Value, in other words, the button input needed
Value C: This is the anim animation speed, 0 being default 
```

### Vanity

```ini
colors = # These following values change the colors of the note types
`outline`: [ # This is the R,G,B,Alpha values for the notes outlines]
`Note Value`: [ # This is the R,G,B,Alpha values for the notes themselves, a seperate line for each note]
```

There is no value for a `no_beat` beat, rather a gap between two beat events will serve that purpose. The looping speed during the `no_beat` area is set with `Value C` and whether or not it loops on its own is set within `Transistions`.

# Settings Structure
These settings define the specifics of the level and mechanics of a charts bpm, as well as some aesthetic settings.
### Visuals
```ini
frame_rate = # This value tells BeatBanger how many frames your `anim` has. The standard has 6, a 3 by 2 grid
bar_position = # This is the Y position of the Beat Bar
screen_flash = # This says whether or not the screen flashes on a transition
```
### Audio
```ini
play_section_sound = # This says whether or not the selection sounds plays from the mod menu
game_over_sound = # This is the path to the sound byte played when losing a level
music_volume = # This controls the default music volume for the stage
sfx_volume = # This controls the default sound effects volume for the stage
voice_volume = # This controls the default voice bank volume for the stage
```
### Stage Settings
```ini
starting_beat = # This beat value is what the first possible beat event starts with
post_song_delay = # This is the amount of seconds the chart waits before returning you when you complete a level
bpm_list = { # The bpm_list holds the variable bpm values and their timings
    "initial":{
        "bpm": # The desired bpm from the beginning of the level, 
        "loop_speed": # Then looping animation from the beginning of the level,
        "note_offset": # The note offset from the beginning of the level,
    },
    beat:{ # optional, only needed if variable bpm
        "bpm": # The bpm beginning at the beat before this bracket, 
        "loop_speed": # The loop_speed beginning at the beat before this bracket,
        "note_offset": # The note offset beginning at the beat before this bracket,
    },
}
```

# Transition Structure
Below are all possible parameters for each type of transition object / section you can utilize. Some of these parameters are required, but some can be omitted from the chart without breaking anything. Omitting non-required parameters will cause the game so set them to a default value.

### Initial Data Object
```ruby
animation : # Path to the sprite sheet located in "/anims/"
sound_fx : # Path to the loop sound effect located in "/sfx/"
looping : # Determines if the animation that's loaded will loop, even without input from the player
background : # Array containing path to background image located in "/textures/"; and whether or no that image is a pattern
transform : # The position / scale of the animation sprite sheet loaded
voice_bank : # Object containing the path to the voice clip directory; and the frequency the clips should play in the level
```

### Transition Object
```ruby
# Params included from initial_data
animation
sound_fx
looping 
background 
transform
voice_bank 

# New params
effects : # The path to the trantition effect sprite sheet located in "/anims/fx"
transition_sound : # Path to the transition sound effect located in "/sfx/"
flip_on_loop : # Causes the image to flip on every animation loop
```
### Last Transition
```ruby
# Params included from transitions
animation 
looping 
background 
transform 
effects 
transition_sound 

# New params
climax_sound : # The very last sound that play when the level ends
```