     THIS PAGE IS A WORK IN PROGRESS! INFORMATION HERE MAY NOT BE 100% ACCURATE

# Transition Structure
Below are all possible parameters for each type of transition object / section you can utilize. Some of these parameters are required, but some can be omitted from the chart without breaking anything. Omitting non-required parameters will cause the game so set them to a default value.

### Initial Data Object
```ini
animation : # Path to the sprite sheet located in "/anims/"
sound_fx : # Path to the loop sound effect located in "/sfx/"
looping : # Determines if the animation that's loaded will loop, even without input from the player
background : # Array containing path to background image located in "/textures/"; and whether or no that image is a pattern
transform : # The position / scale of the animation sprite sheet loaded
voice_bank : # Object containing the path to the voice clip directory; and the frequency the clips should play in the level
```

### Transition Object
```ini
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
```ini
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
