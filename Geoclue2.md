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
It will delay Clight autostart of circa 20s.  
A [PR](https://gitlab.freedesktop.org/geoclue/geoclue/issues/121) was prepared and sent to geoclue2 to fix this issue, and it is now included as part of geoclue2 version 2.5.4.

A new Geoclue issue is once more slowing down Clight startup of 20s as of version 2.5.7, see here: https://gitlab.freedesktop.org/geoclue/geoclue/-/issues/141.