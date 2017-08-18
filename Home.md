Welcome to the Dolphin-Script wiki!

# Introduction
Dolphin-Script is a program which allows you to easily create automation scripts to carry out repetitive actions.

# Script Event Contents
1. [Pause Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events)  
1.1 [Time Pause Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#time-pause-events)  
--1.1.1 [Fixed Pause](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#fixed-pause)  
--1.1.2 [Random Pause](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#random-pause)  
1.2 [Colour Pause Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#colour-pause-events)  
--1.2.1 [Pause While Colour Exists in an Area on Screen](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#pause-while-colour-exists-in-an-area-on-screen)  
--1.2.2 [Pause While Colour Doesn't Exist in an Area on Screen](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#pause-while-colour-doesnt-exist-in-an-area-on-screen)  
--1.2.3 [Pause While Colour Exists in an Area on a Specific Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#pause-while-colour-exists-in-an-area-on-a-specific-window)  
--1.2.4 [Pause While Colour Doesn't Exist in an Area on a Specific Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Pause-Events/#pause-while-colour-doesnt-exist-in-an-area-on-a-specific-window)  
2. [Keyboard Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Keyboard-Events)  
3. [Mouse Move Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-Events)  
3.1 [Mouse Move to Fixed Point](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-Events/#mouse-move-to-fixed-point)  
3.2 [Mouse Move to Random Point in Area](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-Events/#mouse-move-to-random-point-in-area)  
3.3 [Mouse Move to Fixed Point on Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-Events/#mouse-move-to-fixed-point-on-window)  
3.4 [Mouse Move to Random Point in Area on Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-Events/#mouse-move-to-random-point-in-area-on-window)  
3.5 [Mouse Speed](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-Events/#mouse-speed)  
4. [Mouse Move to Colour Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-to-Colour-Events)  
4.1 [Mouse Move to a Colour in an Area on Screen](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-to-Colour-Events/#mouse-move-to-a-colour-in-an-area-on-screen)  
4.2 [Mouse Move to a Colour in an Area on a Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-to-Colour-Events/#mouse-move-to-a-colour-in-an-area-on-a-window)  
4.3 [Mouse Move to Multiple Colours in an Area on a Window](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Move-to-Colour-Events/#mouse-move-to-multiple-colours-in-an-area-on-a-window)
5. [Mouse Click Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events)  
5.1 [Normal Mouse Click Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#normal-mouse-click-events)  
--5.1.1 [Left Mouse Click](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#left-mouse-click)  
--5.1.2 [Middle Mouse Click](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#middle-mouse-click)  
--5.1.3 [Right Mouse Click](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#right-mouse-click)  
5.2 [Hold Mouse Button Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#hold-mouse-button-events)  
--5.2.1 [Hold Left Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#hold-left-mouse-button)  
--5.2.2 [Hold Middle Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#hold-middle-mouse-button)  
--5.2.3 [Hold Right Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#hold-right-mouse-button)  
5.3 [Release Mouse Button Events](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#release-mouse-button-events)  
--5.3.1 [Release Left Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#release-left-mouse-button)  
--5.3.2 [Release Middle Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#release-middle-mouse-button)  
--5.3.3 [Release Right Mouse Button](https://github.com/Lumbridge/Dolphin-Script/wiki/Mouse-Click-Events/#release-right-mouse-button)  

# Basic Usage
The script you create will be made up of individual events which will be carried out in order from top to bottom of the event list.