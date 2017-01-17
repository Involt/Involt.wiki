Placeholder for changes in function and element names.

# 1.1.0 (Moving from Chrome apps to NW)

## Syntax
* syntax can be added as html attributes like in html forms.
* pin can be added as: pin after element name ( `ard button P6`), as `pin-[pin]` class or `pin="[pin]"` attribute
* string attribute is no longer supported, instead just simply use value attribute (not class for more than single word)

## Elements
* toggle, button-toggle are merged into single object
* involt-input is general purpose element for handling interactions with inputs. The Involt checkbox and radio are removed.
* Custom things are depreciated. ( you can still use custom send method)
* Because there is no single page requirement, involt layout is depreciated (it was kind of mistake).
* CSS is simplified, it's easier to edit and renders correctly in cordova

## JQ/JS
* pins are stored in involt.pin arrays: `involt.pin.A` , `involt.pin.P`, `involt.pin.S`
* send and update only works as simple shorthand for `$(this).pinDefine(pin).updateValue(value, true).sendValue();`
* updateValue was redesigned. Now you can choose to update only pin current value or additionally element data value.

## Misc
* BT LE is depreciated (for now).
* Communication functions are within index.html and layout is in app.html as iframe (it allows pagination without reconnecting the device).
* Changes in file structure, manifest.json changed to package.json
* Window dimensions are changed in package.json
* Chrome App specific background.js is removed.
