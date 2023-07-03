THIS PAGE IS A WORK IN PROGRESS

The experimental branch (0.7) changed a LOT of things about how the game works, and so, it just so happened to break a lot of things in mods that depended on class and variable naming.

- Change `getPropertyFromClass('ClientPrefs', 'variableNameHere')` to `getPropertyFromClass('backend.ClientPrefs', 'data.variableNameHere')`
- Change `setPropertyFromClass('ClientPrefs', 'variableNameHere', value)` to `setPropertyFromClass('backend.ClientPrefs', 'data.variableNameHere', value)`
- `camFollowPos` has been removed, instead, use `camGame.scroll`, for example: `getProperty('camGame.scroll.x')`
- callOnLuas has been found to be lagging a LOT, so you will unfortunately have to change it like this: `callOnLuas("callbackNameHere", {})` to `callOnLuas("callbackNameHere", {}, _, {scriptName})`

- All Note Splash variables got replaced from notes, check out the new ones:
1. `noteSplashData.disabled`, setting to true won't spawn a note splash
2. `noteSplashData.texture`, you can for example, force it to use Diamond note splashes by setting it to `noteSplashes/noteSplashes-diamond`
3. `noteSplashData.useGlobalShader`, setting to true will make your custom note use default note splash colors
4. `noteSplashData.r`, default value is -1, you're supposed to put a color hex value in this
5. `noteSplashData.g`, default value is -1, you're supposed to put a color hex value in this
6. `noteSplashData.b`, default value is -1, you're supposed to put a color hex value in this
7. `noteSplashData.a`, default value is 0.6

Don't forget, you can also make `if stringStartsWith(version, '0.6')` if you'd like to make your mod compatible to both versions

MORE SOON, I'M LAZY NOW