Clight [bus api](https://github.com/FedeDP/Clight/wiki/Api) can be used to create nice small scripts.  
An often-requested (source: reddit) feature is the possibility to change DE theme automatically, shifting from a light one during the day, to a dark one, during the night.  

While Clight won't add support for DE-specific code, the feature can be achieved quite easily through its bus api: you can listen on "Time" `PropertiesChanged` signal that is emitted at Sunrise and Sunset.  
Such a script could look like:
```
#!/usr/bin/env python

import dbus
import subprocess
from gi.repository import GLib
from dbus.mainloop.glib import DBusGMainLoop

old_time = -1; # 0 -> day, 1 -> night

def handle_time_change(*args):
    global old_time
    if 'Time' in args[1] and old_time != args[1]['Time']:
        if args[1]['Time'] == 1:
            subprocess.Popen(["lookandfeeltool", "-a", "org.kde.breezedark.desktop"])
        elif args[1]['Time'] == 0:
            subprocess.Popen(["lookandfeeltool", "-a", "org.kde.breeze.desktop"])
        old_time = args[1]['Time']

DBusGMainLoop(set_as_default=True)
bus = dbus.SessionBus()
bus.add_signal_receiver(
    handle_time_change,
    'PropertiesChanged',
    'org.freedesktop.DBus.Properties',
    path='/org/clight/clight'
)

loop = GLib.MainLoop().run()
```

Note that `lookandfeeltool` is a KDE tool. Gnome surely has its own tool.  
Happy scripting!