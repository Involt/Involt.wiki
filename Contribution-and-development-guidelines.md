## Text for previous version... this page requires update
## Introduction
The key to Involt is to "make it simple" to prototype on every step of design process. It should be consistent in visual and coding. Syntax of each element should be similar to each other. To make a simple prototype Involt require from users only basic knowledge about HTML, CSS, Arduino and for more complex projects Javascript/JQuery and eventually Chrome API. The framework works like bridge between software and hardware.

The project backlog is in the issues section.

## Project files
* Involt is Chrome packaged app, it contains basic structure of manifest.json, index.html and background.js.
* involt.js is the main file of framework. Inside this file there are connection, send-receive, JQuery custom methods and CSS convertion functions. 
* framework.js contains UI elements and their functions. This file is not required for involt to work.
* background.js currently is used only to define window dimensions.
* The UI is divided into loader.css and framework.css
* The fonts and JQuery with plugins are included to use the app in offline mode.
* Arduino sketch is included.

You should check the dev branch when you want to work on this project.

## involt.js
* Each functions are stored as object (or class - for proper naming). Depending on which communication type (serial or bluetooth) functions are added by using javascript prototype. These functions have same names, but the content is different. Creating the app and triggering all required functions is at the end of file.
* The data about pin values must be stored in `digitalPins[]` and `analogPins[]` array. The index should be only the number without prefix (For example: pin A0 value is stored in `analogPins[0]`). These arrays are global to make it simple for user to add custom script linked after the involt.js in index.html.
* The JQuery object data names stored for each framework element: `pin, pinNumber, value, value2, min, max, step`. These parameters are defined on app launch and can be changed by using JQuery methods.
* Only framework element should use `.ard` CSS class. The parameters (based on syntax) of each element with this class is defined on app launch (check _IDENTIFY INVOLT OBJECTS AND DEFINE THEIR PARAMETERS_ and involt.defineElement function). The classes are converted to object data and can be accessed for example as JQuery `.data()`. For example you can access pin of each element with `.data("pin")` or `$(this).data("pin");`. The pin number used for index in arrays can be accessed with `.data("pinNumber")`.
* Due to many issues with blocking serial port buffer multi-pin support is depreciated. (Maybe it will return in future).
* The `involt.receive()` function is used by Chrome API to read data. Involt automatically read and update the analog values from Arduino. Before 1.0.3 this function was also used to update the displayed value of each element. It was removed due to high CPU usage. Now UI is updated in 50ms interval inside `analogUpdate` function in framework.js. 
* Currently the app loading disconnect previous sessions to fix the issue of blocking ports which was frustrating. The improvement is possible but requires many changes. This would allow arduino to keep working and not reseting when relaunching app.
* The knowledge about Chrome API shouldn't be required for user to make Involt work.
* Change debugMode to true to read the object data and what string is sent on each event.

## framework.js
* Keep in mind that not every possible UI element should be included in framework. Involt is based only on basic elements to improve user experience. For more specified UI elements user should use JQuery.
* When the new element requires adding a html element to work you should include this in _HTML GENERATED ELEMENTS OF FRAMEWORK_ section.
* UI kit is based on involt JQuery methods.

## background.js
* At this moment this file contains only information about window dimensions.

## Arduino
* The Arduino sketch should be as simple as it's possible. 
* No additional libraries by default.
* The string instead of char arrays are used because it's simple for entry-level users. For prototyping optimalization is not the most important part.

## UI and CSS
* The visual quality is one of main features of Involt.
* UI should be consistent and should contain only classes referred to Involt. Maybe Involt should have extended version of UI kit or elements for wireframeing.
* The UI files of loader and framework should be separated.
* Each element should be proportional to each other.
* The basic font is Source Sans Pro, it's suitable for user interfaces and it's free. Other possible fonts for future: Lato, Open Sans, Roboto etc.
* Chrome Apps blocks less.js in default.

## Plugins
* Actually Involt require plugins for knob and rangeslider element. In earlier versions there was an attempt to include JQuery UI, but this was not worth including only for rangeslider. Maybe in future Involt should be independent.
* JQuery append is based on additional plugin - now it's working as desired.
* It's OK to add support for additional SDK or API but don't make Involt dependent on that.

### Remember to test with Arduino everything you want to contribute.