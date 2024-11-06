# Functions

## module.New(plr)

Creates a leaderstats + hiddenstats folder in the given player instance.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
end)
```

## module:Create(plr,value,name,class)

Creates a new stat in the leaderstats folder with the given parameters.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
end)
```