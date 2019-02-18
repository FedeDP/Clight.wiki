## Dependencies

### Build deps
* libsystemd >= 221 (systemd/sd-bus.h) or elogind (elogind/sd-bus.h)
* libpopt (popt.h)
* gsl (gsl/gsl_multifit.h, gsl/gsl_statistics_double.h)
* libconfig (libconfig.h)
* gcc or clang
* cmake >= 3.5
* pkg-config
* dbus-1 (needed to let pkg-config find SESSION_BUS_DIR variable)

### Optional build deps
* bash-completion (needed only if you wish to have a bash completion script for clight)

### Runtime deps:
* libsystemd
* libpopt
* gsl
* libconfig
* [clightd](https://github.com/FedeDP/Clightd) >= 2.0

### Optional runtime deps:
* Geoclue2 to automatically retrieve user location (no geoclue and no user position specified will disable GAMMA support)
* Upower to honor timeouts between captures, to use different ambient brightness -> screen backlight matching coefficients, to change dimmer timeout and to change dpms timeouts depending on ac state.  
It is also used to add support for keyboard backlight.

## How to build

To build clight, after installing proper dependencies, you just need to issue a:

    $ mkdir build
    $ cd build
    $ cmake ../
    $ make

And, eventually, to install it:

    # make install

That's it.

**It is fully valgrind and cppcheck clean.**

### Valgrind is run with:

    $ alias valgrind='valgrind --tool=memcheck --leak-check=full --track-origins=yes --show-leak-kinds=all -v'

### Cppcheck is run with:

    $  cppcheck --enable=style --enable=performance --enable=unusedFunction