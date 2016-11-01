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
### GetLayers
Returns all layers within the profile
#### Syntax:
```lua
table GetLayers( );
```
#### Example:
```lua
local layers = Profile.GetLayers();
for layerKey, layerValue in pairs(layers) do
	print(layerValue.Name)
end
```
#### Result:
```
Test layer 1
Test layer 2
```

### GetLayerByName
If found, returns the first layer with the given name
#### Syntax:
```lua
layer GetLayerByName(string layerName);
```
#### Example:
```lua
local layer = Profile.GetLayerByName("Test layer 1");
print(layer.Name)
end
```
#### Result:
```
Test layer 1
```