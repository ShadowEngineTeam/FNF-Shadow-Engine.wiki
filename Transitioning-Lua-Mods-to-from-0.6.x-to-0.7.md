THIS PAGE IS A WORK IN PROGRESS

The experimental branch (0.7) changed a LOT of things about how the game works, and so, it just so happened to break a lot of things in mods that depended on class and variable naming.

- Change `getPropertyFromClass('ClientPrefs', 'variableNameHere')` to `getPropertyFromClass('backend.ClientPrefs', 'data.variableNameHere')`
- Change `setPropertyFromClass('ClientPrefs', 'variableNameHere', value)` to `setPropertyFromClass('backend.ClientPrefs', 'data.variableNameHere', value)`
- `camFollowPos` has been removed, instead, use `camGame.scroll`, for example: `getProperty('camGame.scroll.x')`
- callOnLuas has been found to be lagging a LOT, so you will unfortunately have to change it like this: `callOnLuas("callbackNameHere", {})` to `callOnLuas("callbackNameHere", {}, false, {scriptName})`

Don't forget, you can also check for `version` variable to see if you'd like to make your mod compatible to both versions

MORE SOON, I'M LAZY NOW