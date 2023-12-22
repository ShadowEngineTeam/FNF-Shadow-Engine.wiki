# VS Code Extension
[It's highly recommended for you to install it](https://gamebanana.com/tools/10716), as it makes everything easier for you to code in LUA as you don't have to memorize the functions.

Made by Snirozu, also check [DotZZ's Unofficial Lua Script API](https://gamebanana.com/tuts/15333) while I still didn't update the Official one, huge props to them (We are not associated).

# Running a script
There's six types of LUA Scripts you can run:
* A Stage Script, it will only run if the song's stage has been set to the same as its name, it should have the same name as your stage's .json file and should be located inside mods/stages/
* A Note Type Script, it will only run if the said Note Type is being used on the chart, it should be located inside mods/custom_notetypes/
* An Event Script, it will only run if the said Event is being used on the chart, it should be located inside mods/custom_events/
* Song's Script(s), they should be saved inside the song's chart folder, it will only run on this specific song, no matter the difficulty, stage or whatever else.
* Character Script, it will only be run if the specified character is used on the current song. You can use variables `dadName`, `boyfriendName` and `gfName` to check the current character used's name. (`if dadName == 'pico'` for example)
* Global Script, it should be saved in mods/Your-Mod-Name/scripts/, it will run in all songs/difficulties, with no exceptions.
# MOD FOLDER TEMPLATE
* [Mod Template](https://github.com/ShadowMario/FNF-PsychEngine/raw/main/docs/modTemplate.zip)
# API Documentation (OUTDATED)
* [Variables](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API:-Variables)
* [General Functions](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API:-General-Functions)
* [Tweens and Timers](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API:-Tweens-and-Timers)
* [Value Setting and Getting Functions](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API:-Value-Setting-and-Getting-Functions)
* [Functions for Dialogues and Cutscenes](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API:-Functions-for-Dialogues-and-Cutscenes)
* [Custom Sprites/Objects](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API:-Custom-Sprites-Functions)
* [Precaching Stuff](https://github.com/ShadowMario/FNF-PsychEngine/wiki/Lua-Script-API:-Precaching-Functions)

# Example Scripts
### Important:
* [Template Script with all Callbacks explained](https://github.com/ShadowMario/FNF-PsychEngine/blob/main/docs/TemplateScript.lua)
* ~~Template Mod Folder~~ Now's already included inside `mods/modTemplate.zip` of your Psych Engine build

### Cutscenes Examples:
* [Video/Dialogue Example - Video and Dialogue on Bopeebo (Story Mode)](https://drive.google.com/file/d/1o6B9Vq00a8Jo8-PtSqSo6_3PSbT5HhXg/view?usp=share_link)
* [Drag 'n' Drop Dialogue Script (Story Mode) - Put it inside your chart's folder](https://drive.google.com/file/d/15SMMmz5xpNompGne6S7GgEjfqEOu48xx/view?usp=sharing)

### Note Types and Events:
* [Example of a Custom Event - Opponent Fade](https://drive.google.com/file/d/1ysrKh-C7u9hb-uF2HUDs2fo8ch1QszPe/view?usp=sharing)
* [Example of a Custom Note Type TXT - Put it in "custom_notetypes/Orange Note.txt"](https://pastebin.com/raw/Uh3gs2db)

### Stages:
* [Custom Stage Examples - Recreations of Base Game's Stages in LUA](https://drive.google.com/file/d/1BRfDxMsImUYedF4wTRn0Y3HYU_hv7zrF/view?usp=share_link)

### Others:
* [Tween Example - Boyfriend gets bigger on his turn](https://pastebin.com/raw/qtNwJ3vu)
* [Animated Sprite Example - Dad clone behind Dad that only bops his head](https://pastebin.com/raw/QcB5zXYx)
* [Usage of setPropertyFromClass - Game Over Modifications](https://pastebin.com/raw/0bGRzRzA)