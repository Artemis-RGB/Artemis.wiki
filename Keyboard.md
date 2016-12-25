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

### GetKeyPosition
If found, returns the location of the given key. For a list of available keys see [this article](https://msdn.microsoft.com/en-us/library/system.windows.forms.keys(v=vs.110).aspx#Anchor_1).  
_Note:_ This is case-sensitive
#### Syntax:
```lua
GetKeyPosition(string key);
```

#### Example:
```lua
local keyPosition = Keyboard.GetKeyPosition("A");
print("Position X: ".. keyPosition.X .. ", Y: " .. keyPosition.Y);
```

#### Result:
```
Position X: 5, Y: 4
```