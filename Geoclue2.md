## Geoclue issues
If you have got any issue with geoclue (eg: if it asks permissions to accede user location, preventing clight to work), please try to append following lines to /etc/geoclue/geoclue.conf:

```
[clightc]
allowed=true
system=false
users=
```

If issues persist, please fill a bug report.  

Moreover, recent geoclue2 (2.5.1) has some weird issue and it takes an insane amount of time to start.  
It will delay clight autostart of circa 20s.  
A possible fix is to properly set fixed location in clight conf, or just wait.  
You can check that `/usr/lib/geoclue-2.0/demos/where-am-i` script too takes lots of time to start.  
Hopefully this will be fixed in newer versions.