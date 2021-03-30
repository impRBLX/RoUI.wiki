# Documentation

## Getting RoUI Library
You can download the module for use in ROBLOX [here](https://www.roblox.com/library/6587140511/).

## Reading the docs
The code examples throughout this documentation use the following hierarchy within the ROBLOX explorer:

![image](https://user-images.githubusercontent.com/80359818/112923770-e5f25180-90dc-11eb-8c30-c431d63578f6.png)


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

## Setting RoUI Instance Visibility
Three methods exist to set the visibility of RoUI instances.
```lua
frameInstance:Hide(); -- Hides the frame object
frameInstance:Show(); -- Shows the frame object
frameInstance:Visibility(true); -- Shows the frame object
```

## Tweening RoUI Instances
RoUI instances have support for tweening their positions and transparency in a quick manner. Tweening size or other properties will require that you use ROBLOX's `TweenService`.

### Tweening Position
```lua
-- Tweens the frame object to the left of the screen where it is out of view over the course of 1 second
frameInstance:TweenPos(RoUI.DIRECTIONS.LEFT, 1);
```
This method also has support for `callback`, `easingDirection`, and `easingStyle` arguments.
```lua
:TweenPosition(RoUI.DIRECTIONS dir, number speed, function callback, Enum easingDirection, Enum easingStyle)
```

### Tweening Transparency
```lua
-- Tweens the frame object from its current transparency to a transparency of 1 over the course of 2 seconds
frameInstance:TweenTrans(1, 2);
```
Both arguments are actually optional. If no final transparency argument is passed then RoUI will tween transparency to the value (0 or 1) farthest from the current transparency.
```lua
:TweenTrans(number endT, number speed)
```

## Click Effects
RoUI instances, specifically those that inherit ROBLOX's GuiButton class, can have click effects set. Only one effect can be set at a time therefore attempting to bind another effect to a RoUI instance will override the previous one.
```lua
local btnInstance = RoUI(button);

-- Binds the radial grow effect to the button object
-- Whenever the button is clicked a circle will linearly grow outwards as a result of this effect
btnInstance:BindClickEffect(RoUI.CLICK_EFFECTS.RADIAL.GROW, game.Players.LocalPlayer:GetMouse());
```
Here's the method in full:
```lua
:BindClickEffect(RoUI.CLICK_EFFECTS effect, Mouse mouse)
```
A list of all click effects:
* RADIAL.GROW
* RADIAL.SHRINK

## Setting Custom Event Colors
RoUI offers a way to quickly and efficiently set hover and mouse down colors for GuiButtons.
```lua
-- Whenever the button is hovered over its color is updated to a grayish color (150, 150, 150)
btnInstance:SetHoverColor(Color3.fromRGB(150, 150, 150));

-- Whenever the button is pressed its color is updated to dark black (0, 0, 0)
btnInstance:SetPressedColor(Color3.fromRGB(0, 0, 0));
```
These methods will return back to the original color of the button when their events end. Both of these methods work like so:
```lua
:SetHoverColor(Color3 color)
:SetPressedColor(Color3 color)
```

## General Effects
RoUI also has a way to apply general effects that work on all GuiObjects.
```lua
-- Plays a grow then shrink effect
frameInstance:PlayEffect(RoUI.GENERAL_EFFECTS.GROW_SHRINK);
```
```lua
:PlayEffect(RoUI.GENERAL_EFFECTS effect)
```