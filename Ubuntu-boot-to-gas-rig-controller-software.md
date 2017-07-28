# Ubuntu boot to gas rig software
The PC used in the gas rig is a embedded PC that yes does support windows xp and 7 but the graphic driver on windows 7 when under any kind of strain can cause crashing of programs and even blue screens.

A more professional and reliable method of running the gas rig controller on a low power PC is to us a minimal install of Ubuntu Server and install the necessary window manager to load the gas rig GUI.

Ubuntu server is recommended over Ubuntu desktop as the end result will have less services running and a smaller total size.

## Required
* PC supporting Ubuntu 16 (tested on Ubuntu 16.04.2 LTS 32 bit)
* Compiled version of the gas rig program for linux
* PC with internet connection

## Download Ubuntu Server
Download Ubuntu Server of your choice from https://www.ubuntu.com/download/alternative-downloads

For this example [http://releases.ubuntu.com/16.04/ubuntu-16.04.2-server-i386.iso.torrent?_ga=2.224532313.2119285373.1501244978-270306373.1500908925](Ubuntu 16.04.2 Server (32-bit)) was used.

## Install Ubuntu
The following [https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server](link) has a guide to installing Ubuntu server. 
Please ensure on the software step you select 
* Standard system Utilities
* OpenSSH server

## Install addtional software
To give Ubuntu server the ability to load GUI interface we need to intall some addtional software
* X: This is the display server
* Openbox: A light weight window manager 
* Gas rig controller: The program to control the gas rig
* PulseAudio: For sound output

Run the below to install the above (minus the gas rig controller). Notices the "--no-install-recommends" tag below, this stops additional un-required packages being installed.
```bash
sudo apt update
sudo apt install --no-install-recommends xorg openbox pulseaudio
```

## Add user to audio grouop
We now add our usr to the adio group which allows pulse audio to start up and control the sound for applications.
```bash
sudo usermod -a -G audio $USER
```

## Install gas rig controller


## Boot to gas rig
This next stage will make sure that the gas rig controller program is loaded on bootup. We can only load the gas rig controller once X has started. As such next we will write a small shell script, begin by make the file
```bash
sudoedit /opt/kiosk.sh
```
Then past in the below then press Control+X to exit 
```bash
#!/bin/bash

xset -dpms
xset s off
openbox-session &
start-pulseaudio-x11

while true; do
  GasRig
done
```


