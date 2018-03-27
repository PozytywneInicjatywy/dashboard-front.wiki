## Setup timezone

An easy way to setup Raspberry Pi's timezone is to use `sudo dpkg-reconfigure tzdata` command.

![](https://imgur.com/download/17O7Xjf)

## Connect to WiFi

The configuration file for the WiFi connection is located at `/etc/wpa_supplicant/wpa_supplicant.conf`. You have to edit it with any editor, e.g. `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`.    

At the bottom of the file, you have to add the following lines and change the values according to your network: 
 
```
network={
    ssid="ssidOfYourAP"
    psk="passwordOfYourAP"
    scan_ssid=1
}
```

After you edit the file, reconfigure the interface using `wpa_cli -i wlan0 reconfigure`. Check if everything is ok using `ifconfig wlan0` command.

You can get more information at https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

## Cron job for the updater
In order to make the updater run everyday at midnight it's recommended to use cron jobs. Start editing them using `crontab -e` command.   
At the end of the file, add the following line. Keep in mind that your path might be diffrent.  

```
0 0 * * * /home/pi/dashboard-front/bin/update >> /home/pi/dashboard-midnight.log
```

## Autostart
To make the updater run after the Pi boots you have to edit `~/.config/lxsession/LXDE-pi/autostart` file.  
Add the following line at the end of the file. Again, your path can be different.

```
@/home/pi/dashboard-front/bin/update start >> /home/pi/dashboard-boot.log
```

## Disable the blank screen
The blank screen after some inactivity can be disabled by editing `~/.config/lxsession/LXDE-pi/autostart` file.  
Add the following lines at the end of the file.

```
@xset s off
@xset -dpms
@xset s noblank
```

You can also comment out/delete `@xscreensaver -no-splash` line, just to be extra sure.