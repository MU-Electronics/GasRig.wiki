# Ubuntu boot to gas rig software using X11
The PC used in the gas rig is a embedded PC that yes does support windows xp and 7 but the graphic driver on windows 7 when under any kind of strain can cause crashing of programs and even blue screens.

A more professional and reliable method of running the gas rig controller on a low power PC is to us a minimal install of Ubuntu Server and install the necessary window manager to load the gas rig GUI.

Ubuntu server is recommended over Ubuntu desktop as the end result will have less services running and a smaller total size.

## Required
* PC supporting Ubuntu 16 (tested on Ubuntu 16.04.2 LTS 32 bit)
* Compiled version of the gas rig program for linux
* PC with internet connection

## Download Ubuntu Server
Download Ubuntu Server of your choice from https://www.ubuntu.com/download/alternative-downloads

For this example [Ubuntu 16.04.2 Server (32-bit)](http://releases.ubuntu.com/16.04/ubuntu-16.04.2-server-i386.iso.torrent?_ga=2.224532313.2119285373.1501244978-270306373.1500908925) was used.

## Install Ubuntu
The following [link](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server) has a guide to installing Ubuntu server. 
Please ensure on the software step you select 
* Standard system Utilities
* OpenSSH server

## Virtualbox
If your using Virtualbox i advise installing the guest addtions. To do this select "Devices" -> "Insert guest addtions cd"
Then run the below
```bash
mount /dev/cdrom /mnt
cd /mnt
./VBoxLinuxAdditions.run
reboot
sudo usermod --append --groups vboxsf electronics

```

## Install addtional software
To give Ubuntu server the ability to load GUI interface we need to intall some addtional software
* X: This is the display server
* Openbox: A light weight window manager 
* Gas rig controller: The program to control the gas rig
* PulseAudio: For sound output

Run the below to install the above (minus the gas rig controller). Notices the "--no-install-recommends" tag below, this stops additional un-required packages being installed.
```bash
sudo apt-get update
sudo apt-get install --no-install-recommends xorg openbox pulseaudio
```

## Add user to audio grouop
We now add our usr to the adio group which allows pulse audio to start up and control the sound for applications.
```bash
sudo usermod -G audio -a $USER
```

## Install gas rig controller
Place the compiled gasrig software files in
>opt/app
Make the app folder and give permissions
```bash
sudo su
mkdir /opt/app
sudo chown -R electronics:electronics /opt/app/
exit
```
**Copy files from mounted drive**
```bash
cp -r /media/sf_ubuntu_build/GasRig/* /opt/app
```
**Remote application upload to gas rig pc**
```bash
scp -rp /Users/sammottley/Development/qt/GasRig/ubuntu_build/GasRig/* electronics@130.88.237.74:/opt/app
``

Then set the correct ownership of new files is necessary
```bash
sudo chown -R electronics:electronics /opt/app/
```
## Install Labjack Driver
Now we need to install the labjack drivers by running the below
```bash
sudo apt-get install libusb-1.0-0-dev build-essential unzip
wget https://github.com/labjack/exodriver/archive/master.zip
unzip master.zip -d exodriver
cd exodriver/exodriver-master
sudo ./install.sh
```

## Boot to gas rig
This next stage will make sure that the gas rig controller program is loaded on bootup. We can only load the gas rig controller once X has started.

## Shell script
As such next we will write a small shell script, begin by make the file
```bash
sudo su
nano /opt/kiosk.sh
```
Then past in the below then press Control+X to exit 
```bash
#!/bin/bash

xset -dpms
xset s off
openbox-session &
start-pulseaudio-x11

while true; do
  /opt/app/GasRig
done
```
### Ensure the permissions are correct for the new shell script
```bash
exit
sudo chmod +x /opt/kiosk.sh
```
###  Load shell at bootup
Next we need to ensure the new shell script is load on startup run the below to add a service
```bash
sudo su
nano /lib/systemd/system/kiosk.service
```
Replace it's content with the below, [documentation](https://wiki.ubuntu.com/SystemdForUpstartUsers):
```BASH
[Unit]
Description=Main application
After=x11-common.service

[Service]
User=electronics
ExecStart=/bin/sh -ec "exec sudo -u electronics startx /etc/X11/Xsession /opt/kiosk.sh -- -nocursor"

[Install]
WantedBy=multi-user.target
```

### Reload the daemon
Now we must reload the daemon so it loads our new service
```bash
systemctl daemon-reload
systemctl enable kiosk.service
systemctl start kiosk.service
```

### Check service is running
The below commands will help debug any issue with the service.
```bash
systemctl list-unit-files | grep enabled
systemctl | grep running.
systemctl | grep kiosk.
``` 
Or reboot the vm and view to startup logs
```bash
journalctl -b0 SYSLOG_PID=1
```

### Correct permissions for X11
Ensure X11 has the correct permissions to start, run the below and select anybody.
```bash
exit
sudo dpkg-reconfigure x11-common
```

## Remove bootup text
For an end product the bootup text should be removed to do this run the below
```bash
nano /etc/default/grub
```
Edit the file to ensure it looks like the below
```bash
GRUB_DEFAULT=0
GRUB_HIDDEN_TIMEOUT=0
GRUB_HIDDEN_TIMEOUT_QUIET=true
GRUB_TIMEOUT=0
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
GRUB_GFXMODE=1280x1014
```
Now to set the splash reolution
```bash
sudo gedit /etc/grub.d/00_header
```
Find (control + ^ + w to find)
> set gfxmode=${GRUB_GFXMODE}

Add the below to the bottom 
>set gfxpayload=keep


Now update the grub
```bash
sudo update-grub
```

## Install LCD touchscreen driver
To support the touch screen installed on the gas rig run the following
```bash
wget http://www.eeti.com.tw/touch_driver/Linux/20151022/eGTouch_v2.5.5814.L-x.tar.gz
mkdir touchscreen
tar xf "eGTouch_v2.5.5814.L-x.tar.gz" -C /home/electronics/touchscreen
cd "touchscreen/eGTouch_v2.5.5814.L-x"
sudo su
./setup.sh
```
Select when asked
> Y; 2; 1;

Now reboot the PC
```bash
reboot
```

### Calibrate the touchscreen
Run the below
```bash
sudo apt-get install xinput-calibrator
```

Run xinput calivrator to find X,Y coordinates 
```bash
sudo su
xinput_calibrator --output-type xinput
exit
```

Update X.org with the coordinates
```bash
sudo nano /usr/share/X11/xorg.conf.d/10-evdev.conf
```

## Fix monitor resolution
Run the below
```bash
sudo nano /usr/share/X11/xorg.conf.d/40-monitor.conf
```
Past in the below
```
Section "Monitor"
  Identifier  "VGA1"
  Option      "PreferredMode" "1280x1024"
EndSection
```

Run the below
```bash
sudo nano /usr/share/X11/xorg.conf.d/30-graphic.conf
```
Past in the below
```
Section "Device"
    Identifier      "Intel Integrated"
    Driver          "intel"
EndSection
```

Run the below
```bash
sudo nano /usr/share/X11/xorg.conf.d/50-screen.conf
```
Past in the below
```
Section "Screen"
    Identifier      "Default Screen"
    DefaultDepth  24
    SubSection "Display"
            Depth          24
            Modes         "1280x1024"  "1024x768"   "640x480"
    EndSubSection
EndSection
```

Now we need to add the persistent new modeline. Run the below
```bash
cvt 1280 1024
```
The output will be similar to the below
> 1280x1024 59.89 Hz (CVT 1.31M4) hsync: 63.67 kHz; pclk: 109.00 MHz
> Modeline "1280x1024_60.00"  109.00  1280 1368 1496 1712  1024 1027 1034 1063 -hsync +vsync

Run the below
```bash
/usr/share/X11/xorg.conf.d/40-monitor.conf
```
Past in the below with your mode line
```
Section "Monitor"
  Identifier  "VGA1"
  Modeline   "1280x1024_60.00"  109.00  1280 1368 1496 1712  1024 1027 1034 1063 -hsync +vsync
  Option      "PreferredMode" "1280x1024_60.00"
EndSection
```

Run the below to reboot the PC
```bash
sudo reboot
```

## Test
Run the below to see if the gas rig succesfully loads, or obviously just reboot the PC
```bash
sudo systemctl start kiosk.service
```

## Future reading
* http://www.omgubuntu.co.uk/2014/07/create-ubuntu-kiosk
* https://thepcspy.com/read/building-a-kiosk-computer-ubuntu-1404-chrome/
* https://ask.fedoraproject.org/en/question/8301/how-do-i-change-my-monitors-resolution/
