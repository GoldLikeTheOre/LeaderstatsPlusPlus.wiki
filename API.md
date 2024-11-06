# Functions

## module.New(plr: Player)

Creates a leaderstats + hiddenstats folder in the given player instance.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
end)```

## module.New(plr: Player)

Creates a leaderstats + hiddenstats folder in the given player instance.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
end)