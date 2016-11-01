The Keyboard variable lets you interact with the currently active keyboard.

## Properties
### Name
Returns the name of the keyboard.

#### Example:
```lua
print("Current keyboard: ".. Keyboard.Name);
```

#### Result:
```
Current keyboard: K95 RGB
```

## Functions
### PressKeys
Presses each letter in the provided string
#### Syntax:
```lua
PressKeys(string keys);
```
#### Example:
```lua
Keyboard.PressKeys("Hello!");
```