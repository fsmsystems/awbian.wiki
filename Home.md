Welcome to the AWbian wiki!
![AWbian key Bindings](http://awbian.com/wp-content/uploads/2014/09/awbiankeys.png)
# AutoRun
All autorun apps are launched by .xinitrc file
> xscreensaver -nosplash &

# Dual Screen
Copy next line in .xinitrc file. Where VGA1 and HDM1 are the displays showed by xrandr
> xrandr --output VGA1 --mode 1280x1024 --output HDMI1 --mode 1280x1024 --right-of VGA1 &

# TIPS
Problems with Oracle Java JDK??
> apt-get install wmname

> wmname LG3D

> echo 'wmname LG3D &' >> .xinitrc