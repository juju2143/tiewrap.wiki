1. Install your distro's SDL2 dev package (`sdl2-config` should be in your `PATH`)
2. This repository have submodules, make sure you downloaded them correctly using `git clone --recursive` or `git submodule init && git submodule update`, or just don't and untar your own Duktape release tarball in there
3. Customize Duktape according to its instructions, if you want
4. `make`
5. `./tiewrap test.js`