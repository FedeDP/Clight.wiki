## Dependencies

### Build deps
* libsystemd >= 221 (systemd/sd-bus.h) or elogind (elogind/sd-bus.h)
* libudev or libeudev
* libpopt (popt.h)
* gsl (gsl/gsl_multifit.h, gsl/gsl_statistics_double.h)
* libconfig (libconfig.h)
* gcc or clang

### Runtime deps:
* shared objects from build libraries
* [clightd](https://github.com/FedeDP/Clightd) >= 2.0

### Optional runtime deps:
* Geoclue2 to automatically retrieve user location (no geoclue and no user position specified will disable GAMMA support)
* Upower to honor timeouts between captures, to use different ambient brightness -> screen backlight matching coefficients, to change dimmer timeout and to change dpms timeouts depending on ac state.

## How to build

To build clight, after installing proper dependencies, you just need to issue a:

    $ make

And, eventually, to install it:

    # make install

That's it.
To Uninstall:

    # make uninstall

## How to run it
Clight is a 0-conf software; therefore, you only have to enable its systemd timer:

    $ systemctl --user enable clight.timer

Note that timer is needed to let clight starts in a fully defined environment (eg: with no timer clight starts in a non-X environment because it is started before reaching Xorg session).  
It will delay clight startup for 5s.  
Finally, a desktop file to take a fast screen backlight recalibration, useful to be binded to a keyboard shortcut, is installed too, and it will show up in your applications menu.  