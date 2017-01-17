## Introduction

The key to Involt is to "make it simple" to prototype on every step of design process. It should be consistent in visual and coding. Syntax of each element should be similar to each other. To make a simple prototype Involt require from users only basic knowledge about HTML, CSS, Arduino and for more complex projects Javascript. The framework works like bridge between software and hardware.

It should be easy to adapt Arduino project into app or injecting hardware interactions into existing html prototype. 

The framework is focused on designers, students, makers and entry-level users. By focusing on simplicity, Involt features may be disappointing for developers. Involt is not complex platform and it shouldn't cover everything. 

The project backlog is in the issues section.

_Because sometimes I'm working on some features outside of github you should contact me before adding features. Check the issues to see what is currently improved with next release._

## Project files
* Project has moved from chrome packaged app to node webkit. It has the basic structure required for node webkit app. The mobile version is cordova/phonegap based. It's important that framework is "out of the box" solution, it's one of the main benefits from user site.
* Metadata is in package.json and config.xml (for cordova).
* Phonegap build is recommended way to handle the mobile setup.
* Files structure must allow user to work both in NW and PG without changing files or moving them. (Only settings.js has to be changed).
* Avoid NPM dependencies on desktop. Mobile still uses them for PG build.


## Communication
* Pins in Involt automatically updates their states in software and hardware.
* Functions related to communication are located in involt.js and involt global object.
* The framework works as iframe within main window. In main window communication with hardware occurs. It allows to keep connection and variables between pages.
* Connection can be established directly or with loader, connection must occur at the beginning, not in middle of app.
* Currently one connection can be held at once, this may change in future.
* Communication method and default settings are in settings.js
* Communication functions are consistent and are common as much as possible. 
* The variables (pin states) are passed to iframe context and they are accessible from both iframe and main window. The postMessage slows down the communication so it's not used.

## Involt.js
* It contains global object,variables and basic setup to connect directly or with loader.
* Depending on connection type, their functions are added with object.prototype into involt object.
* Functions are shared between different methods if possible
* There are small improvements to work on android, the code should avoid them as much as possible.
* It's allowed to change function names and their structure because user don't have to know how they work and what they do.
* No JQuery and other dependencies in this file. Only chrome API. The loader is created with plain JS.
* Get more info in console by setting debugMode to true in settings.js. 
* The behavior of parsing function should be as much efficient as possible, future changes may occur.
* Some changes in object scope and loading order (ready events) may occur.

## Framework
* The framework is based on JQuery and custom JQuery methods.
* These methods makes the pin states consistent.
* Involt should support HTML inputs and forms in unnoticeable way.
* The element parameters are defined by class or html attributes. Their consistency and semantics must be logical.
* Avoid adding parameters that are related to only single element.
* These parameters are stored in JQuery object data. (Attributes for inputs are also in html props).
* The elements can manipulate the pin arrays but for updating their target value use JQuery .data(value, [value]).
* String pins and value pins are separated so the arduino sketch can handle them. The receiving pin array contains both strings and values.
* Inputs behave differently in form.
* Additional plugins are used but they may be removed in future.
* The loader is not a part of framework script.
* Some elements requires appending additional divs to make them work.
* Don't add complex objects and interactions - if something is harder to handle from framework side there are JQuery methods (or at last pure javascript functions from involt object) to do them on their own.
* It should be possible to edit the elements visually without touching the JS.
* Read-only elements are interval-based, this may change in future. Currently there are no methods related to them.

## Arduino
* Arduino sketch should be as simple as possible
* No additional libraries required.
* Parsing the data is made with char arrays instead of strings. However strings are used to simplify the usage for entry level users.
* Lower baudrates will not work correctly.

## UI and CSS
* Visual consistency is one of important features of involt.
* Changes may occur but they must be consistent.
* The CSS must be easy to manipulate and leave to user freedom in changes.

## Plugins
* There are plugins to handle definition of object when appending new objects and knob/rangeslider.
* New plugins should be avoided
* No additional dependencies in communications

### Remember to test with Arduino everything you want to contribute.

## Checklist for tests

Before I make automated tests in future (how to do this with hardware?), listed elements must work:

* Loading Involt with Loader (serial and BT)
* Loading Involt without Loader (serial and BT)
* Check with Cordova (with and without loader)
* Compare communication performance when changing communication methods (within sketch)
* If changes in framework: test JQuery methods (all)
* If changes in CSS: check on mobile.
* Try to check with recent Node-webkit (and cordova?) version.