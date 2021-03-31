# Documentation

## Getting RoUI Library
You can download the module for use in ROBLOX [here](https://www.roblox.com/library/6587140511/).

## Reading the docs
The code examples throughout this documentation use the following hierarchy within the ROBLOX explorer:

![image](https://user-images.githubusercontent.com/80359818/112923770-e5f25180-90dc-11eb-8c30-c431d63578f6.png)

## RoUI Containers
These are containers that hold important data relating to the ROBLOX instances you create. They are required to do anything with RoUI and creating one is straightforward:
```lua
local RoUI = require(game:GetService("ReplicatedStorage").RoUI);

local screen = script.Parent;
local frame = screen:WaitForChild("Frame");
local button = frame:WaitForChild("TextButton");

local RoUIContainer, frameObj, btnObj = RoUI { frame, button };
```
This creates a new RoUIContainer holding two new frame and button objects. Creating a new container will always first return the container itself and then the instances you passed in turned into RoUIObjects. RoUIObjects are how you interact with the various components of RoUI. If you would like to add/remove an object to a RoUIContainer later you can.
```lua
RoUIContainer:InsertObject(GuiObject instance)
RoUIContainer:RemoveObject(GuiObject instance)
```

## Visibility Methods
```lua
RoUIContainer:Show() -- All UIObjects in a RoUIContainer become visible
RoUIContainer:Hide() -- All UIObjects in a RoUIContainer become invisible
RoUIContainer:Visibility(boolean bool) -- All UIObjects in a RoUIContainer become the bool passed
RoUIObject:Show() -- UIObject becomes visible
RoUIObject:Hide() -- UIObject becomes invisible
RoUIObject:Visibility(boolean bool) -- UIObject becomes the bool passed
````

## RoUI Effects
Effects are a neat way of interacting with RoUIObjects. There are two main methods when it comes to creating/getting effects:
```lua
RoUIContainer:CreateEffect(string effName, function handlerFunc)
RoUIContainer:GetEffect(string effName)
```
Alternatively, you can access effects via `RoUIContainer.UIEffects` which holds a table of effects (keys are the effect name and values are RoUIEffect instances). Here's an example of creating a basic slide left effect:
```lua
local slideLeftEffect = RoUIContainer:CreateEffect("SlideLeft", function(inst)
    inst:TweenPosition(UDim2.new(-1, 0, inst.Position.Y.Scale, inst.Position.Y.Offset), Enum.EasingDirection.In, Enum.EasingStyle.Back, 1);
end);
```

### Binding Effects
Using these effects is also very easy. The first way to use an effect is to simply call it like a function.
```lua
slideLeftEffect(frame); -- Note how ROBLOX's Frame GuiObject is being passed
```
The argument you pass into the call will be relayed to the handler function you created for the effect therefore it should always be a ROBLOX GuiObject. An alternative to this is.
```lua
frameObj:PlayEffect(slideLeftEffect); -- Note how :PlayEffect() is called on a RoUIObject not a ROBLOX instance
```
The PlayEffect method will also return a tween if possible (this being the final tween of the effect for built-in effects).

RoUI provides powerful methods for binding effects to certain events. Let's say you have a button that when clicked moves a frame out of screen to the left using the SlideLeft effect created earlier. This can be done using the following method:
```lua
RoUIContainer:BindEffect(RoUIObject affectedObject, GuiObject eventInstance, RoUIEffect effect, string eventName, function callback)
```
So there's a lot going on here but to break it all down the first argument will be the object that is going to be affected by the effect (it must be of type RoUIObject). The second argument must be of type GuiObject and is where the actual event originates from. Then comes the effect which should be of type RoUIEffect. Now comes the the eventName (e.g. MouseButton1Click) which will be linked to the eventInstance passed in the second argument. Finally is the callback which is optional and will trigger alongside the effect whenever the event occurs. Here's an example:
```lua
-- When button's MouseButton1Click event is triggered then the slideLeftEffect will play on frameObj
RoUIContainer:BindEffect(frameObj, button, slideLeftEffect, "MouseButton1Click");
```

Let's say you have a lot of buttons in your GUI and you want to create a radial grow effect whenever they're clicked on. This is actually one of RoUI's built-in effects and it can be easily applied using this method:
```lua
RoUIContainer:BindEffectToButtons(RoUIEffect effect, string eventName, function callback)
```
This method allows you to bind an event to *all* buttons within a RoUIContainer. Once again the callback is totally optional. So in this case we want the radial grow effect to play whenever a button is clicked:
```lua
RoUIContainer:BindEffectToButtons(RoUIContainer:GetEffect("!RadialGrow"), "MouseButton1Click");
```
![ExampleGif](https://user-images.githubusercontent.com/80359818/113020378-8c2b6f00-9150-11eb-8411-932190618cec.gif)

All built-in effects begin with an exclamation mark to help distinguish them from user-created effects. Using RoUIEffects you can also quickly create a custom hover effect for the button(s) in your container:
```lua
RoUIContainer:BindEffectToButtons(RoUIContainer:CreateEffect("HoverEnter", function(inst)
	inst.AutoButtonColor = false;
	inst.BackgroundColor3 = Color3.fromRGB(175, 128, 33);
end), "MouseEnter");

RoUIContainer:BindEffectToButtons(RoUIContainer:CreateEffect("HoverLeave", function(inst)
	inst.AutoButtonColor = false;
	inst.BackgroundColor3 = Color3.fromRGB(255, 187, 49);
end), "MouseLeave");
```
![Hover Example](https://user-images.githubusercontent.com/80359818/113020903-0d830180-9151-11eb-8611-75ee4b4a3d44.gif)

Just like you can bind effects you can also unbind them:
```lua
RoUIContainer:UnbindEffect(RoUIObject objectAffected, string eventName)
RoUIContainer:UnbindEffectFromButtons(string eventName)
```

There's currently no way to delete an effect, however, simply setting its value in the `RoUIContainer.UIEffects` table to nil will suffice and ROBLOX's garbage collector will handle the rest.
```lua
RoUIContainer.UIEffects["SlideLeft"] = nil;
```

## Helper Methods
* Tween Color - Easily tween an instance's color
```lua
RoUIObject:TweenColor(string propName, Color3 newColor, number speed, Enum.EasingStyle easeStyle, Enum.EasingDirection easeDir)

-- Example:
RoUIObject:TweenColor("BackgroundColor3", Color3.fromRGB(255, 255, 255);
```
* Tween Transparency - Easily tween an instance's transparency
```lua
RoUIObject:TweenTransparency(number newTransparency, number speed, Enum.EasingStyle easeStyle, Enum.EasingDirection easeDir)

-- Example:
RoUIObject:TweenTransparency(1);
```

## Built-In Effects
There are currently **2** built-in effects:
* RadialGrow - Creates a semi-transparent circle within an instance that extends outwards
* GrowShrink - Creates a growing then shrinking effect on an instance
* Grow - Grow an instance by a certain %
* Shrink - Shrink an instance by a certain %
* 360 - Rotate an instance 360 degrees
* Shake - Rotate an instance multiple times creating the appearance of shaking