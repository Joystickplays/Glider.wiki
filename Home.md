Welcome to the Glider wiki!
Glider is a Roblox UI library that only requires a few lines of code to create a modern, animated UI.

---
Glider is optimized for UNC-supported LuaU environments. To start using the library within these environments, use this line:
```lua
local gliderLibrary = loadstring(game:HttpGet("https://raw.githubusercontent.com/Joystickplays/Glider/refs/heads/main/glider.lua"))()
```

And set your GUI's properties like name.
```lua
gliderLibrary.set({
	title = "GUI name",
	barBackgroundImage = "rbxassetid://123456789", -- Faint, smooth background image to personalize
	barBorderColor = Color3.fromRGB(0, 0, 0) -- Translucent border around the menu
})
```
