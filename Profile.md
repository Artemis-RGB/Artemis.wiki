The Profile variable lets you interact with the profile the LUA script resides in.  
A profile contains a list of [layers](https://github.com/SpoinkyNL/Artemis/wiki/Layers), you can retrieve one or more layers using the functions described below.

## Properties
| Name | Type   | Description                             | Get | Set |
|:-----|:-------|:----------------------------------------|:---:|:---:|
| Name | string | Returns the name of the current profile | Yes | No  |

#### Example:
```lua
print("Current profile: ".. Profile.Name);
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

---
### GetLayerByName
If found, returns the first layer with the given name
#### Syntax:
```lua
layer GetLayerByName(string layerName);
```
#### Example:
```lua
local layer = Profile.GetLayerByName("Test layer 1");
print(layer.Name);
```
#### Result:
```
Test layer 1
```