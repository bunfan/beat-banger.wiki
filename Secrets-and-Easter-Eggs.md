## Undertale Game Over

On the "Toriel" level, you can trigger the game over screen from Undertale by losing the level without hitting any notes.
This can be achieve by letting the level run without pressing anything, or by spamming keys to fail before the first note arrives.

## Komdog Level

To unlock this secret level, there are two steps.

* Complete the demo version of Beat Banger
* Type `demogang` in the console on the main menu of the current version of that game.

This easter egg works by looking for a file written in your appdata folder called `beat_banger_data.json`.
Inside of that file there are two lines of JSON code
```
{
    "levelsUnlocked": 0,
    "played_demo": true
}
```
As long as `played_demo` is set to true in the Beat Banger Demo data folder, the Easter egg will download from the BunFan database, provided you have an internet connection.