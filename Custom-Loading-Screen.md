**Note:** These instructions are exclusively to 1.0.3+ downloaded builds, as it only works in the Mod Folder of the current loaded Mod.

The Loading Screen file is very simplistic compared to a PlayState script, and supports only HScript due to Lua taking too long to initialize.

<hr>

## Setup
Go to `mods/My-Mod/data/` and create a `LoadingScreen.hx` file, every song in your mod will now be using this Loading Screen script.

If you want to check for a specific song, you can use a switch case like this:

```haxe
switch(Paths.formatToSongPath(PlayState.SONG.song))
{
    case 'darnell':
        //Will only load this part of the code in Darnell
    case 'lit-up':
        //Will only load this part of the code in Lit Up
    case '2hot':
        //Will only load this part of the code in 2Hot
    case 'blazin':
        //Will only load this part of the code in Blazin
}
```
<hr>

## Functions, Methods and Variables
#### Functions
`onCreate()` - Post super.create function, called once on Loading Screen start.
`onUpdate(elapsed:Float)` - Post super.update function, called every frame.
#### Methods
`getLoaded()` - Get how many files have been successfully loaded or failed to load currently.<br>
`getLoadMax()` - Get how many files it is supposed to load.<br>
`addBehindBar(obj:FlxBasic)` - Inserts an instance behind the Progress Bar, recommended over `add`<br>
#### Variables
`intendedPercent` - same as `getLoaded() / getLoadMax()`, ranges from `0` to `1`.<br>
`curPercent` - Progress bar's visual percentage, it slowly lerps to the `intendedPercent` value.<br>
`barGroup` - A <a href="https://api.haxeflixel.com/flixel/group/FlxSpriteGroup.html">FlxSpriteGroup</a> that contains `barBackground` and `bar`.<br>
`barBackground` - Contained inside `barGroup`, it's the black background behind the moving progress bar.<br>
`bar` - Contained inside `barGroup`, it's the white moving progress bar that scales accordingly to `curPercent`'s value.<br>
`barWidth` - How wide `bar` should be when `curPercent equals to `1``<br>
`game.stateChangeDelay` - Makes the Loading Screen take longer to finish, recommended for development purposes or a custom transition.<br>

<hr>

## Examples
[Base Game Recreation/Template](https://drive.google.com/file/d/1pZNK2Y2KrWOMxA-Iegmt0n1XcvAduGGp/view?usp=sharing) - Move this as `mods/My-Mod/data/LoadingScreen.hx`<br>
[Dragon Ball Z: Budokai 3 - Loading Minigame](https://drive.google.com/file/d/1sXR-tmOOeeHk2T0_fBajpuigesDug6c0/view?usp=sharing) - Saibamen spawn randomly on screen, mash WASD/Arrow keys to make them spawn faster, this also delays the loading screen by 10 seconds for testing purposes.