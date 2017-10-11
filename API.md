These are the built-in modules that comes with Tiewrap. Modules and properties in italics are planned, but not implemented yet.

# _canvas_

Holds drawing-related properties, aims to be more or less compatible with its HTML5 equivalent.

# console

Standard console object for writing to stdout/stderr.

    console.log('Hello World!');

# process

Holds some process-related methods and properties, akin to its Node.js equivalent.

## argv

Array holding command-line arguments.

## quit(returnvalue)

Immediately quits the program. Can take an optional return value as its argument.

    process.quit();

## version

String holding the Tiewrap version, usually taken from `git describe`.

# require

Used to call another script as a module, Node.js-style.

# _window_

Holds methods and properties related to the SDL window.

## _title_

Gets or sets the window's title.