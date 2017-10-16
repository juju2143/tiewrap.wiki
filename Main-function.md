So you're wondering, if it's not clear from `main.c`, what happens in the `main()` function? Well, look no further.

1. SDL is initialized and a window is created
2. Duktape is initialized with a bunch of built-in modules, ready to use
3. Script given on command line is ran, if not a default one is provided
    * It is possible to call `process.quit()` here and skip straight to the end of the program and no window ever shows up, although you'd need a valid display. If not you can always run it with the `SDL_VIDEODRIVER=dummy` environment variable.
4. After the script finished, the SDL event loop runs indefinitely until you either call `process.quit()` or close the window (you can cancel the latter, though), and all events you defined in your script should fire accordingly.
5. Once the event loop ends, the program quits.