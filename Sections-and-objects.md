Glider provides you with sections to organize your tools into separate categories/screens.

```lua
section = gliderLibrary.newSection("Section name")
```
![Sections](https://github.com/user-attachments/assets/5b6991fc-4023-4124-8122-0061bffd7328)


Add objects into your section:
```lua
section:newObject(objectType, properties)
```
---
Use the object types available and their optional properties:

## Text block
> A card text with a title and a description.  
>
> ![Text block](https://github.com/user-attachments/assets/532eaf90-d574-4f70-807c-d8d7920a98e0)

```lua
section:newObject("paragraph", {
	TitleText = "The upper, bigger text of the card",
	Text = "Description of the card"
})
```
## Button
> A button, that you can click. (shocking)  
>
> ![Button](https://github.com/user-attachments/assets/d71562f9-27d4-4d8d-8a53-01d3cabcb6d4)

```lua
section:newObject("button", {
	Label = "Description of the button",
	OnButtonClicked = function()
		print("Callback on click")
	end
})
```
## Toggle
> A toggle with 2 states; on and off  
>
> ![Toggle](https://github.com/user-attachments/assets/7cf4512f-17ef-45ae-8f39-c915ae27d02f)

```lua
section:newObject("toggle", {
	Label = "Description of the toggle",
	OnToggleChanged = function(state)
		print("Callback on toggle")
	end
})
```
## Seekbar/Slider
> A seekbar/slider that allows for number adjusting, with snappable values
>
> ![Seekbar](https://github.com/user-attachments/assets/73cb4711-1d54-45b8-8352-7b77421a5dfe)
```lua
section:newObject("seekbar", {
	Label = "Description of the seekbar/slider",
	MaxValue = 7,
	SnapInterval = 1,
	DefaultValue = 5,
	OnProgressChanged = function(progress)
		print("Callback on progress changed")
	end
})
```
## Input
> An input box  
>
> ![Input](https://github.com/user-attachments/assets/d0164f1e-59b2-4c32-91a3-524d01e1d457)

```lua
section:newObject("input", {
	Label = "Description of the input",
	PlaceholderText = "The input hint",
	OnInputChanged = function(text)
		print("Callback on input changed")
	end
})
```
