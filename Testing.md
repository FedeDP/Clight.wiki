## Submitting bug reports

Before submitting any bug report, please try to run clight with "verbose" option enabled.  
Then upload clight log in your issue.

## Geoclue issues
If you have got any issue with geoclue, please try to append following lines to /etc/geoclue/geoclue.conf:

```
[clightc]
allowed=true
system=false
users=
```

If issues persist, please fill a bug report.