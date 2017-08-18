Welcome to the Dolphin-Script wiki!

# Introduction
Dolphin-Script is a program which allows you to easily create automation scripts to carry out repetitive actions.

# Script Event Contents
1. [Pause Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#pause-events)  
1.1 [Time Pause Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#time-pause-events)  
--1.1.1 [Fixed Pause](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#fixed-pause)  
--1.1.2 [Random Pause](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#random-pause)  
1.2 [Colour Pause Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#colour-pause-events)  
--1.2.1 [Pause While Colour Exists in an Area on Screen](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#pause-while-colour-exists-in-an-area-on-screen)  
--1.2.2 [Pause While Colour Doesn't Exist in an Area on Screen](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#pause-while-colour-doesnt-exist-in-an-area-on-screen)  
--1.2.3 [Pause While Colour Exists in an Area on a Specific Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#pause-while-colour-exists-in-an-area-on-a-specific-window)  
--1.2.4 [Pause While Colour Doesn't Exist in an Area on a Specific Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#pause-while-colour-doesnt-exist-in-an-area-on-a-specific-window)  
2. [Keyboard Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#keyboard-events)  
3. [Mouse Move Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-events)  
3.1 [Mouse Move to Fixed Point](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-fixed-point)  
3.2 [Mouse Move to Random Point in Area](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-random-point-in-area)  
3.3 [Mouse Move to Fixed Point on Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-fixed-point-on-window)  
3.4 [Mouse Move to Random Point in Area on Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-random-point-in-area-on-window)  
3.5 [Mouse Speed](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-speed)  
4. [Mouse Move to Colour Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-colour-events)  
4.1 [Mouse Move to Colour in Area on Screen](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-colour-in-area-on-screen)  
4.2 [Mouse Move to Colour in Area on Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-colour-in-area-on-window)  
4.3 [Mouse Move to Multiple Colours in Area on Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-move-to-multiple-colours-in-area-on-window)
5. [Mouse Click Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#mouse-click-events)  
5.1 [Normal Mouse Click Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#normal-mouse-click-events)  
--5.1.1 [Left Mouse Click](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#left-mouse-click)  
--5.1.2 [Middle Mouse Click](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#middle-mouse-click)  
--5.1.3 [Right Mouse Click](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#right-mouse-click)  
5.2 [Hold Mouse Button Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#hold-mouse-button-events)  
--5.2.1 [Hold Left Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#hold-left-mouse-button)  
--5.2.2 [Hold Middle Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#hold-middle-mouse-button)  
--5.2.3 [Hold Right Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#hold-right-mouse-button)  
5.3 [Release Mouse Button Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#release-mouse-button-events)  
--5.3.1 [Release Left Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#release-left-mouse-button)  
--5.3.2 [Release Middle Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#release-middle-mouse-button)  
--5.3.3 [Release Right Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Home/_edit#release-right-mouse-button)  

# Basic Usage
The script you create will be made up of individual events which will be carried out in order from top to bottom of the event list.

# Pause Events
## Time Pause Events
Time pauses are used to create a delay between actions in the script, in the image below we have a 1 second pause after each mouse move event.  
[![Pause Event Example](https://i.gyazo.com/e45d5d08e85790d1629ef6600e243802.gif)](https://gyazo.com/e45d5d08e85790d1629ef6600e243802)

### Fixed Pause
A fixed pause will pause the script for an exact number of seconds before continuing to the next event in the event list.

### Random Pause
A random pause is one which will pause for a random amount of time between the two bounds set. E.g. If the lower bound is 4 seconds and the upper bound is 7 seconds then the script will pause for a random time between 4 and 7 seconds before continuing.

## Colour Pause Events
Colour Pauses can be used to make the script wait until a certain colour exists (or doesn't exist) in an area before moving on with the rest of the script.

### Pause While Colour Exists in an Area on Screen
This event will pause the script while a colour exists in a specified area on screen.
### Pause While Colour Doesn't Exist in an Area on Screen
This event will pause the script while a colour doesn't exist in a specified area on screen.
### Pause While Colour Exists in an Area on a Specific Window
This event will pause the script while a colour exists in a specified area on a specified window.
### Pause While Colour Doesn't Exist in an Area on a Specific Window
This event will pause the script while a colour doesn't exist in a specified area on a specified window.

# Keyboard Events
Keyboard events can be used to send keyboard input.  
[A List of Special Keys to use in the Keyboard Event can be found here.](https://msdn.microsoft.com/en-us/library/system.windows.forms.sendkeys.send(v=vs.110).aspx)  
[![Keyboard Event Example](https://i.gyazo.com/4a5f5aeea1e3aaaf1df36861313ca15f.gif)](https://gyazo.com/4a5f5aeea1e3aaaf1df36861313ca15f)

# Mouse Move Events
## Mouse Move to Fixed Point
This event will move the mouse cursor to a specified pixel.
## Mouse Move to Random Point in Area
This event will move the mouse cursor to a random point inside a specified area.  
[![Area Mouse Move Example](https://i.gyazo.com/a578ab96933e309d7d2d6d4c68b1d292.gif)](https://gyazo.com/a578ab96933e309d7d2d6d4c68b1d292)

## Mouse Move to Fixed Point on Window
This event will move the mouse cursor to a specified pixel on a specified window.
## Mouse Move to Random Point in Area on Window
This event will move the mouse cursor to a random point inside a specified on a specified window.
## Mouse Speed
The Mouse Speed setting will determine how fast the mouse will travel for all mouse move events, it can be changed on the mouse move event tab by changing the value contained in the number spinner or by dragging the Track-Bar.  
[![Mouse Speed Controls](https://i.gyazo.com/78c7ad6c35fbcdb3d11321557aad614d.png)](https://gyazo.com/78c7ad6c35fbcdb3d11321557aad614d)  

# Mouse Move to Colour Events
## Mouse Move to Colour in Area on Screen
## Mouse Move to Colour in Area on Window
## Mouse Move to Multiple Colours in Area on Window

# Mouse Click Events
## Normal Mouse Click Events
### Left Mouse Click
This event will click the left mouse button then release it.
### Middle Mouse Click
This event will click the middle mouse button then release it.
### Right Mouse Click
This event will click the right mouse button then release it.

## Hold Mouse Button Events
### Hold Left Mouse Button
This event will hold down the left mouse button until a release left mouse button event is used.
### Hold Middle Mouse Button
This event will hold down the middle mouse button until a release middle mouse button event is used.
### Hold Right Mouse Button
This event will hold down the right mouse button until a release right mouse button event is used.

## Release Mouse Button Events
### Release Left Mouse Button
This event will release the left mouse button from being held down by a hold left mouse button event.
### Release Middle Mouse Button
This event will release the middle mouse button from being held down by a hold middle mouse button event.
### Release Right Mouse Button
This event will release the right mouse button from being held down by a hold right mouse button event.