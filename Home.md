Welcome to the Dolphin-Script wiki!

# Introduction
Dolphin-Script is a program which allows you to easily create automation scripts to carry out repetitive actions.

## Usage
The script you create will be made up of individual events which will be carried out in order from top to bottom of the event list.

## Pause Events
### Time Pauses
Time pauses are used to create a delay between actions in the script.  
In the image below we have a pause after each mouse move event for 1 second each.

[![Pause Event Example](https://i.gyazo.com/e45d5d08e85790d1629ef6600e243802.gif)](https://gyazo.com/e45d5d08e85790d1629ef6600e243802)

#### Fixed Pause
A fixed pause is one which will pause for an exact number of seconds before moving on.

#### Random Pause
A random pause is one which will pause for a random amount of time between the two bounds set. E.g. If the lower bound is 4 seconds and the upper bound is 7 seconds then the script will pause for a random time between 4 and 7 seconds before continuing.

### Colour Pauses
Colour Pauses can be used to make the script wait until a certain colour exists (or doesn't exist) in an area before moving on with the rest of the script.

#### Entire Screen Check
This event will check the area on the screen which was registered and not on a specific window.

#### Specific Window Check
This event will check for a colour inside a specific area on a window.

## Keyboard Events
Keyboard events can be used to send keyboard input.

[![Keyboard Event Example](https://i.gyazo.com/4a5f5aeea1e3aaaf1df36861313ca15f.gif)](https://gyazo.com/4a5f5aeea1e3aaaf1df36861313ca15f)

## Mouse Move Events


## Mouse Move Colour Events


## Mouse Click Events

