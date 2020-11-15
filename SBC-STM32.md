# Preparing an SBC - STM32 Specific

A Raspberry Pi 3/3+/4 is recommended (Raspberry Pi Zero and lower than a 3 (i.e. the original and 2b) are not supported)

## Prepare the Raspberry Pi - Stable Builds

DuetPi is the official Debian image based on Raspbian that is customised for the Duet 3. If you are not very familiar with the Raspberry Pi, it is strongly recommended to use it instead of the stock Raspbian image.

There are two versions of DuetPi available, one with and one without a GUI:

* [DuetPi Lite](https://pkg.duet3d.com/DuetPi-lite.zip) without GUI
* [DuetPi](https://pkg.duet3d.com/DuetPi.zip) with GUI

These versions are targeted at ARMv7 processors like the Raspberry Pi 3 or 4.

Once downloaded, use a flashing application like Win32DiskImager or baleanaEtcher. You can follow the [official Raspberry Pi instructions](https://www.raspberrypi.org/documentation/installation/installing-images/) for further details.

When the image of your choice has been flashed, the Duet 3 can be connected to via the hostname "duet3". It comes preconfigured with mDNS enabled (via avahi), SSH activated and the standard credentials "pi" and "raspberry". To set up WiFi, you can edit "wpa_supplicant.conf" on the SD card (boot partition) but this must be done before booting the pi for the first time.

## Prepare the Raspberry Pi - Latest Unstable/Beta Builds

Follow the instructions as above but switch to the unstable channel is required. SSH into your SBC and follow the instructions below

```
wget -q https://pkg.duet3d.com/duet3d.gpg
wget -q https://pkg.duet3d.com/duet3d-unstable.list
sudo mv duet3d.gpg /etc/apt/trusted.gpg.d/
sudo mv duet3d-unstable.list /etc/apt/sources.list.d/duet3d-unstable.list
sudo chown root:root /etc/apt/trusted.gpg.d/duet3d.gpg
sudo chown root:root /etc/apt/sources.list.d/duet3d-unstable.list
sudo rm /etc/apt/sources.list.d/duet3d.list
sudo apt update
```
Then install the appropriate version of the Duet Control Software for the version of the firmware you want to use.  

## Installing Unstable Build 3.2 Beta 2

Follow the instructions as above but switch to the unstable channel if required.  
Downgrade the firmware on the STM32 board first.  
SSH into your SBC and follow the instructions below

```
sudo apt-get install duetsoftwareframework=3.2.0-beta2 duetcontrolserver=3.2.0-beta2 duetruntime=3.2.0-beta2 duetsd=1.1.0 duetsoftwareframework=3.2.0 duettools=3.2.0-beta2 duetwebcontrol=3.2.0-beta2 duetwebserver=3.2.0-beta2 reprapfirmware=3.2.0-beta2-1
```

## Installing Unstable Build 3.2 Beta 1

Follow the instructions as above but switch to the unstable channel if required.  
Downgrade the firmware on the STM32 board first.  
SSH into your SBC and follow the instructions below

```
sudo apt-get install duetsoftwareframework=3.2.0-beta1+1 duetcontrolserver=3.2.0-beta1+1 duetsd=1.0.7 duettools=3.2.0-beta1+1 duetwebserver=3.2.0-beta1 duetwebcontrol=3.2.0-beta1+2 reprapfirmware=3.2.0-beta1+1-1 duetruntime=3.2.0-beta1+1
```