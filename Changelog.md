## v1.0.4
* Major changes in involt.js
* Involt works like JQuery Plugin.
* New JQuery methods that are Involt functions: pinDefine, sendValue, updateValue, sendString, pinSwap.
* Defining Involt custom element is now more flexible with new methods and by way how it defines parameters.
* Syntax is now more user friendly - now it's easier to work with many Involt elements. (Improved syntax readability)
* Arduino sketch improvements. Now direct mode is not default and added autoPinMode to automatically define pinMode for upcoming pin data (It's default but it can be turned off when we are mixing digital inputs and outputs).
* Improved performance.
* Changes in documentation.
* New tutorial and getting started page (explained JQuery support)

## v1.0.3
* Major changes in involt.js
* Reduced CPU usage especially when receiving data from Arduino.
* Fixed problems when connecting to device, fixed problems with connection ID.
* JQuery objects rather than static variables (improved JS/JQuery support and performance in some objects, now it's easier to use involt with your custom script).
* Removed JQuery UI as required plugin.
* Send/receive additional pins is now easier. There is a new tutorial which describes how to do this.
* Changes in syntax, removed CSS multi-pins support (It's possible not by using CSS but by custom JQuery or using non-direct mode in arduino sketch).
* Improved Arduino sketch (chromeSend function is now more flexible).
* Added radio and checkbox
* Divided CSS of loader and UI kit
* New website and documentation.
* Changes in tutorials.
* New pages on Involt wiki.
* Backlog on issues page.

## v1.0.2
* Added knob-send.
* Created "multiple pins" feature in some objects.
* Redesigned "bar" to automatically scale element to CSS width.
* Recreated loader and fixed error messages on port connecting.
* Small changes in UI.


## v1.0.1
* Changed data read functions. (reduced CPU usage)
* Fixed knob function
* Changes in slider and JQuery compatibility
* Fixed CSS for loader
* Fixed error with reading additional analog pins with index number greater than 9

## v1.0
* Improved UI kit
* Added hover element
* Changes in syntax
* Changed Slider from HTML input to JQuery UI element
* Improved functions & JQuery compatibility
* Merged two sketches with direct & non-direct mode

### Older versions are not available on Github.