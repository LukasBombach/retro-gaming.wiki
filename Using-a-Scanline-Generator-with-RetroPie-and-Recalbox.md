If you want a specifically retro feeling for your games, you can use a scanline generator to get the look of old CTR screens on modern TFTs. This video demonstrates the difference it makes.

https://www.youtube.com/watch?v=iiIVmwqic-A

Scanline generators are actual pieces of hardware that sit between your Raspberry and your screen. A popular choice is the SGL3000 v2. They usually have VGA ports which means you also need a HDMI to VGA adapter and a VGA gender changer to connect everything. The VGA adapter and gender changer cost about 10$ (total), a scanline generator might cost up to 40$.

Notes for further writing


> Edit the config.txt file

> Connect with ssh
> mount -o remount, rw /boot
> nano /boot/config.txt
> reboot

> https://github.com/recalbox/recalbox-os/wiki/Edit-the-config.txt-file-(EN)

> Video Settings

> In the recalbox.conf I setted global.videomode=default.
> In /boot/config.txt I have this:

> hdmi_group=2 (DMT)
> hdmi_mode=9 (mode 9 800×600 4:3)
> hdmi_drive=1 (I’m using an HDMI converter).

> To know your mode you can do from the terminal tvservice -m CEA or tvservice -m DMT (in my case I needed the second) and it will show you which one is the preferred mode (in my case mode 9 but also mode 4 was supported).

> http://blog.recalbox.com/forums/topic/how-to-setup-very-low-resolution-monitor/

>  HDMI_MODE

> https://www.raspberrypi.org/documentation/configuration/config-txt.md