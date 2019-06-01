Clight offers a very nice and clean Bus API; this should make quite simple to build an applet for it.  

It has three main object paths: 
* `/org/clight/clight`
* `/org/clight/clight/Conf`
* `/org/clight/clight/Conf/Timeouts`

## /org/clight/clight

### Bus Methods

| Method | IN | IN values | OUT | OUT values |
|-|:-:|-|:-:|-|
| Calibrate | | | | |
| Inhibit | b | <ul><li>Whether to inhibit dimmer module(true) or not(false)</li></ul> | | |

* `Calibrate` will trigger a new webcam capture
* `Inhibit` will inhibit DIMMER module. Useful where "org.freedesktop.PowerManagement.Inhibit" API is not supported.

### Read-only Bus Properties

| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| Version | s | Clight version | | ✔ |
| Sunrise | t | Next sunrise time in seconds since epoch | ✔ | |
| Sunset | t | Next sunset time in seconds since epoch | ✔ | |
| Time | i | Current daytime: 0 -> Day, 1 -> Night | ✔ | |
| InEvent| b | Whether clight is inside an event | ✔ | |
| DisplayState | i | Current display state (0 -> ON, 1 -> DIMMED, 2 -> OFF (DPMS) | ✔ | |
| PmState | i | Current pm state (0 -> OFF, 1 -> INHIBITED by freedesktop, 2 -> INHIBITED by cligh api | ✔ | |
| CurrentBlPct | d | Current backlight percentage | ✔ | |
| CurrentKbdPct | d | Current keyboard backlight percentage | ✔ | |
| CurrentAmbientBr | d | Latest ambient brightness | ✔ | |
| CurrentTemp | i | Current screen temperature | ✔ | |
| Location | (dd) | Current user location as seen by Clight | ✔ | |

## /org/clight/clight/Conf

### Bus Methods

| Method | IN | IN values | OUT | OUT values |
|-|:-:|-|:-:|-|
| Store | | | | |

* `Store` will dump current configuration to user conf.

### Read-only Bus Properties
| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| Location | (dd) | User-fixed location, as read by conf file | | ✔ |
| Sunrise | s | User-fixed sunrise time, as read by conf file | | ✔ |
| Sunset | s | User-fixed sunset time, as read by conf file | | ✔ |

### Bus Properties

| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| NoAutoCalib | b | Whether auto calibration is disabled | | |
| NoKbdCalib | b | Whether keyboard backlight calibration is disabled | | |
| AmbientGamma | b | Whether ambient-brightness gamma is enabled | | |
| NoSmoothBacklight | b | Whether backlight transitions are smooth | | |
| NoSmoothDimmerEnter | b | Whether dimmer entering transitions are smooth | | |
| NoSmoothDimmerExit | b | Whether dimmer leaving transitions are smooth | | |
| NoSmoothGamma | b | Whether gamma transitions are smooth | | |
| NumCaptures | i | Number of captures to be taken | | |
| SensorName | s | Sensor to be used | | |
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
| AcDimmer | i | Timeout for dimmer on AC | | |
| BattDimmer | i | Timeout for dimmer on BATT | | |
| AcDpmsStandby | i | Timeout for dpms standby on AC | | |
| AcDpmsSuspend | i | Timeout for dpms suspend on AC | | |
| AcDpmsOff | i | Timeout for dpms off on AC | | |
| BattDpmsStandby | i | Timeout for dpms standby on BATT | | |
| BattDpmsSuspend | i | Timeout for dpms suspend on BATT | | |
| BattDpmsOff | i | Timeout for dpms off on BATT | | |

* When a timeout property is written, its value will immediately be used.

## /org/clight/clight/Modules

For each [Module](https://github.com/FedeDP/Clight/wiki/Modules) in Clight, its state is exported.  

### Read-only Bus Properties

| Prop | OUT | OUT values | Emits-Change | Const |
|-|:-:|-|:-:|-|
| BACKLIGHT | u | Module' state | ✔ | |
| LOCATION | u | Module' state | ✔ | |
| UPOWER | u | Module' state | ✔ | |
| GAMMA | u | Module' state | ✔ | |
| SIGNAL | u | Module' state | ✔ | |
| BUS | u | Module' state | ✔ | |
| DIMMER | u | Module' state | ✔ | |
| DPMS | u | Module' state | ✔ | |
| XORG | u | Module' state | ✔ | |
| INHIBIT | u | Module' state | ✔ | |
| USERBUS | u | Module' state | ✔ | |
| CLIGHTD | u | Module' state | ✔ | |
| INTERFACE | u | Module' state | ✔ | |

Where possible modules' states are:
* 0 -> IDLE (not yet started)
* 1 -> STARTED_DISABLED (module disabled by conf/cmdline arguments)
* 2 -> DISABLED (module that got disabled at runtime)
* 3 -> RUNNING (module is running)
* 4 -> DESTROYED (module has been destroyed)

Note that IDLE modules become either RUNNING or DISABLED.  
But DISABLED modules gets immediately DESTROYED.  
Thus, most of the time, you will only see RUNNING and DESTROYED states.