THIS PAGE IS A WORK IN PROGRESS

The experimental branch (0.7) changed a LOT of things about how the game works, and so, it just so happened to break a lot of things in mods that depended on class and variable naming.

- Change `getPropertyFromClass('ClientPrefs', 'variableNameHere')` to `getPropertyFromClass('backend.ClientPrefs', 'data.variableNameHere')`
- Change `setPropertyFromClass('ClientPrefs', 'variableNameHere', value)` to `setPropertyFromClass('backend.ClientPrefs', 'data.variableNameHere', value)`

MORE SOON, I'M LAZY NOW