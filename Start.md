## Starting clight

As clight strives to be a 0-conf software, it ships a xdg autostart desktop file.  
This way, if your DE is xdg-compliant, clight will be automatically started for you.  
If your DE is not xdg-compliant or you are running a WM, please add `clight` to your starting script (eg: .xinitrc).

Finally, a desktop file to take a fast screen backlight recalibration, useful to be binded to a keyboard shortcut, is installed too, and it will show up in your applications menu.  

**Remember to enable Clightd systemd unit!**  
`sudo systemctl enable clightd.service`
