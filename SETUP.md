# raspi-config

`sudo raspi-config`

- i2c

# config

`sudo nano /boot/firmware/config.txt`
```
[all]
hdmi_group=2
hdmi_mode=87
hdmi_cvt 1024 600 60 6 0 0 0

dtoverlay=waveshare-ads7846,penirq=25,xmin=3660,xmax=120,ymin=90,ymax=4030,speed=50000,swapxy

dtparam=i2c_arm=on
dtoverlay=i2c-rtc,ds3231

disable_splash=1
```

`sudo apt install xserver-xorg-input-evdev`  
`sudo nano /usr/share/X11/xorg.conf.d/45-evdev.conf` paste from 45-evdev.conf  
`sudo nano /usr/share/X11/xorg.conf.d/99-calibration.conf` paste from 99-calibration.conf

# RTC

`sudo apt install util-linux-extra`
```

`sudo nano /etc/rc.local`
/sbin/hwclock -s
exit0
```

`sudo nano /etc/default/hwcloc`
```
HWCLOCKACCESS=no
```

`sudo hwclock -r` read from rtc  
`sudo hwclock -w` set to rtc  
`sudo hwclock -s` set from rtc

# Print Screen

`sudo nano /etc/xdg/openbox/rpd-rc.xml`
```
scrot ~/Pictures/Screenshots/%Y-%m-%d-%H%M%S_\$wx\$h_scrot.png
```

# pi-apps

`sudo wget -qO- https://raw.githubusercontent.com/Botspot/pi-apps/master/install | bash`

- More RAM (ZRAM)
- Syncthing
- Screenshot
- Fastfetch
- Neofetch
- Arduino
- LibreOffice
- Gimp
- Inkscape
- Drawing
- Kolourpaint
- Celeste Classic

# apt apps

`sudo apt install vim`  
`sudo apt install openvpn`  

# flatpak apps

`sudo apt install flatpak`  
`flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`  

`flatpak run io.mgba.mGBA`  
`flatpak install flathub net.kuribo64.melonDS`  
`flatpak install flathub org.ppsspp.PPSSPP`  
