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

## module:Set(plr,target,value)

Sets the value of the stat. If it doesn't exist, the stat is automatically created.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
	task.wait(1)
	leaderstats:Set(plr,"Points",1)
end)
```

## module:Increment(plr,target,value)

Increases the value of the stat. If it doesn't exist, the stat is automatically created.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
	task.wait(1)
	leaderstats:Increment(plr,"Points",1)
end)
```

## module:Decrement(plr,target,value)

Decreases the value of the stat. If it doesn't exist, the stat is automatically created.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
	task.wait(1)
	leaderstats:Decrement(plr,"Points",1)
end)
```

## module:Destroy(plr,target)

Destroys the stat.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
	task.wait(10)
	leaderstats:Destroy(plr,"Points",1)
end)
```

## module:Conceal(plr)

Creates clones of all of that player's values and hides the original values. Every clone will have the value of "-".
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
	leaderstats:Conceal(plr)
end)
```

## module:Hide(plr,target)

Hides the stat if it exists.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
        task.wait(1)
	leaderstats:Hide(plr,"Points")
end)
```

## module:Reveal(plr,target)

Reveals the stat if it exists.
```lua 
local module = require(game.ServerScriptService["Leaderstats++"])

game.Players.PlayerAdded:Connect(function(plr)
	local leaderstats = module.New(plr)
	leaderstats:Create(plr,0,"Points","Number")
        task.wait(1)
	leaderstats:Hide(plr,"Points")
        task.wait(1)
	leaderstats:Reveal(plr,"Points")
end)
```

# Signals

## NewLeaderstats

Runs everytime module.New() is ran.

## NewStat

Runs everytime a new stat is created.