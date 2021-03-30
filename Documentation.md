# Documentation

## Getting RoUI Library
You can download the module for use in ROBLOX [here](https://www.roblox.com/library/6587140511/).

## Reading the docs
The code examples throughout this documentation uses the following hierarchy within the ROBLOX explorer:
[[explorer.png|ROBLOX Explorer Example]]

## Creating RoUI Instances
To create a new RoUI Instance simply call the module as a function.
```lua
local RoUI = require(game:GetService("ReplicatedStorage").RoUI);

local screen = script.Parent;
local frame = screen:WaitForChild("Frame");
local button = frame:WaitForChild("TextButton");

-- Here two new RoUI instances are created
local frameInstance = RoUI(frame);
local buttonInstance = RoUI(button);
```