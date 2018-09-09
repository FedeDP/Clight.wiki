Clight offers a very simple and clean Bus API; this should make quite simple to build an applet for it.  

## Bus Methods

| Method | IN | IN values | OUT | OUT values |
|-|:-:|-|:-:|-|
| Calibrate | | | | |
| Inhibit | b | <ul><li>Whether to inhibit dimmer module(true) or not(false)</li></ul> | | |
| SetBacklightCurve | uad | <ul><li>Target AC state</li><li>Array of 11 values to be used to match backlight from 0.0 to 1.0</li></ul> | | |
| SetGamma | ui | <ul><li>Target time of day</li><li>New gamma value</li></ul> | | |

* "Calibrate" will trigger a new webcam capture
* "Inhibit" will inhibit DIMMER module. Useful where "org.freedesktop.PowerManagement.Inhibit" API is not supported.
* "SetBacklightCurve" will change currently used backlight curve to match ambient brightness to screen backlight. AC states -> 0 = On AC, 1 = On Battery
* "SetGamma" will change gamma temperature for desired daytime. -> Daytime -> 0 = Day, 1 = Night (ie: post-sunset)

## Bus Properties
Moreover, some bus properties are exposed too.

| Prop | OUT | OUT values | Emits-Change |
|-|:-:|-|:-:|
| Version | s | Clight version | |
| Sunrise | t | Sunrise time in seconds since epoch | ✔ |
| Sunset | t | Sunset time in seconds since epoch | ✔ |
| Time | i | Current daytime: 0 -> Day, 1 -> Night, 2 -> Inside an event | ✔ |
| Dimmed | b | Whether clight is in dimmed state | ✔ |
| CurrentBrPct | d | Current brightness percentage | ✔ |