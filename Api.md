Clight offers a very nice and clean Bus API; this should make quite simple to build an applet for it.  

It has three main object paths: 
* [/org/clight/clight](https://github.com/FedeDP/Clight/wiki/Api#orgclightclight)
* [/org/clight/clight/Conf](https://github.com/FedeDP/Clight/wiki/Api#orgclightclightconf)
* [/org/clight/clight/Conf/Timeouts](https://github.com/FedeDP/Clight/wiki/Api#orgclightclightconftimeouts)

Moreover, Clight offers [freedesktop Screensaver](https://github.com/FedeDP/Clight/wiki/ScreenSaver-Specification) API too:
* [/org/freedesktop/ScreenSaver](https://github.com/FedeDP/Clight/wiki/Api#orgfreedesktopscreensaver)

## /org/clight/clight

### Bus Methods

| Method | IN | IN values | OUT | OUT values |
|-|:-:|-|:-:|-|
| Calibrate | | | | |
| Inhibit | b | <ul><li>Whether to inhibit dimmer module(true) or not(false)</li></ul> | | |
| Load | s | <ul><li>Absolute path to custom module to be loaded</li></ul> | | |
| Unload | s | <ul><li>Absolute path to custom module to be unloaded</li></ul> | | |


* `Calibrate` will trigger a new webcam capture
* `Inhibit` will inhibit DIMMER and DPMS modules. Useful where "org.freedesktop.ScreenSaver" API is not available.  
Note that it is internally redirected to org.freedesktop.ScreenSaver.Inhibit method, thus behaviour is the same.

### Read-only Bus Properties

| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| Version | s | Clight version | | ✔ |
| ClightdVersion | s | Clightd found version | | ✔ |
| Sunrise | t | Next sunrise time in seconds since epoch | ✔ | |
| Sunset | t | Next sunset time in seconds since epoch | ✔ | |
| DayTime | i | Current daytime:<ul><li>0 -> Day</li><li>1 -> Night</li></ul> | ✔ | |
| InEvent| b | Whether clight is inside an event | ✔ | |
| DisplayState | i | Current display state: <ul><li>0 -> ON</li><li>1 -> DIMMED</li><li>2 -> OFF (DPMS)</li><li>3 -> DIMMED and OFF</li></ul> | ✔ | |
| AcState | i | Current AC state: <ul><li>0 -> ON_AC</li><li>1 -> ON_BATTERY</li></ul> | ✔ | |
| LidState | i | Current lid state: <ul><li>0 -> OPEN</li><li>1 -> CLOSED</li><li>2 -> DOCKED</li></ul> | ✔ | |
| Inhibited | b | Whether clight is currently inhibited | ✔ | |
| BlPct | d | Current backlight percentage | ✔ | |
| KbdPct | d | Current keyboard backlight percentage | ✔ | |
| AmbientBr | d | Latest ambient brightness | ✔ | |
| Temp | i | Current screen temperature | ✔ | |
| Location | (dd) | Current user location as seen by Clight | ✔ | |
| ScreenComp | d | Current screen-emitted brightness compensation value | ✔ | |

## /org/clight/clight/Conf

### Bus Methods

| Method | IN | IN values | OUT | OUT values |
|-|:-:|-|:-:|-|
| Store | | | | |

* `Store` will dump current configuration to user conf.

### Read-only Bus Properties
| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| NoBacklight | b | Whether BACKLIGHT tool is enabled | | ✔ |
| NoGamma | b | Whether GAMMA tool is enabled | | ✔ |
| NoDimmer | b | Whether DIMMER tool is enabled | | ✔ |
| NoDpms | b | Whether DPMS tool is enabled | | ✔ |
| NoScreen | b | Whether SCREEN tool is enabled | | ✔ |
| ScreenSamples | i | Bucket size for SCREEN snapshots | | ✔ |

### Bus Properties

| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| ScreenContrib | d | Screen-emitted brightness contribution to ambient brightness | | |
| Sunrise | s | User-fixed sunrise time, as read by conf file | | |
| Sunset | s | User-fixed sunset time, as read by conf file | | |
| Location | (dd) | User-fixed location, as read by conf file | | |
| InhibitAutoCalib | b | Whether inhibition will pause auto calibration | | |
| NoAutoCalib | b | Whether auto calibration is disabled | | |
| NoKbdCalib | b | Whether keyboard backlight calibration is disabled | | |
| AmbientGamma | b | Whether ambient-brightness gamma is enabled | | |
| NoSmoothBacklight | b | Whether backlight transitions are smooth | | |
| NoSmoothDimmerEnter | b | Whether dimmer entering transitions are smooth | | |
| NoSmoothDimmerExit | b | Whether dimmer leaving transitions are smooth | | |
| NoSmoothGamma | b | Whether gamma transitions are smooth | | |
| NumCaptures | i | Number of captures to be taken | | |
| SensorName | s | Sensor to be used | | |
| SensorSettings | s | Sensor settings to be used for camera captures | | |
| BacklightSyspath | s | Backlight syspath of internal laptop's monitor | | |
| EventDuration | i | Duration of an event | | |
| DimmerPct | d | Dimmed state backlight level in pct | | |
| Verbose | b | Whether verbose logging is enabled | | |
| BacklightTransStep | d | Backlight step of each transition, in pct | | |
| DimmerTransStepEnter | d | Dimmer step of each transition, in pct, while dimming | | |
| DimmerTransStepExit | d | Dimmer step of each transition, in pct, while undimming | | |
| GammaTransStep | i | Gamma step of each transition | | |
| BacklightTransDuration | i | Backlight duration of each step's transition | | |
| GammaTransDuration | i | Gamma duration of each step's transition | | |
| DimmerTransDurationEnter | i | Dimmer duration of each step's transition, while dimming | | |
| DimmerTransDurationExit | i | Dimmer duration of each step's transition, while undimming | | |
| DayTemp | i | Daily screen temperature | | |
| NightTemp | i | Night screen temperature | | |
| AcCurvePoints | ad | Ambient brightness to backlight level curve points on AC | | |
| BattCurvePoints | ad | Ambient brightness to backlight level curve points on BATT | | |
| ShutterThreshold | d | Shuttered capture threshold | | | 
| GammaLongTransition | b | Whether redshift-like gamma transition is enabled | | | 

* When a property is written, its value will immediately be used.

## /org/clight/clight/Conf/Timeouts

### Bus Properties

| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| AcDayCapture | i | Timeout between captures during the day on AC | | |
| AcNightCapture | i | Timeout between captures during the night on AC | | |
| AcEventCapture | i | Timeout between captures during an event on AC | | |
| BattDayCapture | i | Timeout between captures during the day on BATT | | |
| BattNightCapture | i | Timeout between captures during the night on BATT | | |
| BattEventCapture | i | Timeout between captures during an event on BATT | | |
| AcDimmer | i | Timeout for DIMMER tool on AC | | |
| BattDimmer | i | Timeout for DIMMER tool on BATT | | |
| AcDpms | i | Timeout for DPMS tool on AC | | |
| BattDpms | i | Timeout for DPMS tool on BATT | | |
| AcScreen | i | Timeout for SCREEN tool on AC | | |
| BattScreen | i | Timeout for SCREEN tool on BATT | | |

* When a timeout property is written, its value will immediately be used.

## /org/freedesktop/ScreenSaver

### Bus Methods

| Method | IN | IN values | OUT | OUT values |
|-|:-:|-|:-:|-|
| Inhibit | ss | <ul><li>Application name</li><li>Reason for inhibition</li></ul> | u | A new inhibition cookie |
| UnInhibit | u | <ul><li>Inhibition cookie</li></ul> | | |
| SimulateUserActivity | | | | |
| GetActive | | | b | Whether inhibition is active or not |