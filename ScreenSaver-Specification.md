Since version 4.0, Clight implements and offers _org.freedesktop.ScreenSaver_ API in place of supporting _org.freedesktop.PowerManagement.Inhibited_ signal.  

[ScreenSaver spec](https://people.freedesktop.org/~hadess/idle-inhibition-spec/re01.html) is better in virtually any way, as it is really meant to pause screen dimming and dpms/screensaver kicking in. Thus, for example: 
* Inhibition is only held for videos
* Chromium will only keep is inhibition ON while you're in a tab that is playing video. If you change tab, ScreenSaver inhibition will be dropped.

Instead, PowerManagement API is meant to inhibit powersave functions like suspend to ram/disk.  
Consequently it is used by eg: chrome while listening to music, your torrent application to inhibit suspend while downloading, etc etc.  

Sadly, ScreenSaver spec does not have an _Inhibited_ signal, thus Clight cannot know whether an inhibition has been requested to eg: your DE power manager.  
Consequently Clight has to provide the API implementation itself.   
It works like this:  
1. A program (Clight) creates a well known bus interface (org.freedesktop.ScreenSaver)
2. Other programs call org.freedesktop.ScreenSaver.Inhibit/UnInhibit when needed
3. Clight receives the request and paused its dimmer/dpms tools

But you cannot have multiple programs offering same bus name in dbus; therefore first program that will request org.freedesktop.ScreenSaver bus name will take its ownership.  
This means that in major DEs ScreenSaver API will probably be provided by their power manager, instead of Clight.  
In this case Clight starts monitoring dbus for org.freedesktop.ScreenSaver requests (same as `busctl --user monitor org.freedesktop.ScreenSaver`), and acts accordingly, as if these requests were made directly to it.  

Finally, note that Clight implements { _Inhibit, UnInhibit, GetActive, SimulateUserActivity_ } methods, as it can be seen in its [API wiki page](https://github.com/FedeDP/Clight/wiki/Api#orgfreedesktopscreensaver). 

## Chromium/Chrome notes
Sadly it seems like chromium defaults to avoid inhibition for unknown Desktop Environment, as you can see [here](https://github.com/chromium/chromium/blob/3d20e20f2efed870510c5482b60ad71b80f2cc61/services/device/wake_lock/power_save_blocker/power_save_blocker_x11.cc#L441).
Thus, if you are on a WM, chromium will fallback to avoid gaining any inhibition lock at all.  
Moreover on Gnome, Pantheon, Unity and Cinnamon `org.gnome.SessionManager` interface will be used instead.
This means that for Clight inhibition to work in all those environments (both WMs and Gnome-related), you should force chromium to use freedesktop API, by starting it with:
`XDG_CURRENT_DESKTOP=XFCE chromium`

An issue has been [opened](https://bugs.chromium.org/p/chromium/issues/detail?id=1013812) on chromium to default to org.freedesktop.ScreenSaver on unknown environments; **the fix will be probably available starting with version 80.**

Thanks to @mindrunner for its time spent testing, finding a solution and opening chromium issue for his i3 setup!