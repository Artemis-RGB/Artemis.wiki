The Keyboard variable lets you interact with the currently active keyboard.

## Properties
| Name   | Type   | Description                                                                                   | Get | Set |
|--------|--------|-----------------------------------------------------------------------------------------------|-----|-----|
| Name   | string | Returns or sets the name of the current keyboard.                                             | Yes | No  |
| Slug   | string | Returns or sets the slug (clean name) of the current keyboard.                                | Yes | No  |
| Width  | int    | Returns the width of the current keyboard, each column represents a column of real-life keys. | Yes | No  |
| Height | int    | Returns the height of the current keyboard, each row represents a row of real-life keys.      | Yes | No  |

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