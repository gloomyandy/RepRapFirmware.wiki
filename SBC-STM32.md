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

## Automated Method

### Prepare the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 RC 2

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_RC_2.sh
sudo chmod 755 RRF_STM_3_2_RC_2.sh
./RRF_STM_3_2_RC_2.sh
```

This does everything from the manual section below.  

### Prepare the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 4

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_4.sh
sudo chmod 755 RRF_STM_3_2_Beta_4.sh
./RRF_STM_3_2_Beta_4.sh
```

This does everything from the manual section below.  

### Prepare the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 3.2

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_3.2.sh
sudo chmod 755 RRF_STM_3_2_Beta_3.2.sh
./RRF_STM_3_2_Beta_3.2.sh
```

This does everything from the manual section below.

### Prepare the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 2

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_2.sh
sudo chmod 755 RRF_STM_3_2_Beta_2.sh
./RRF_STM_3_2_Beta_2.sh
```

This does everything from the manual section below.

### Prepare the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 1

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/jaysuk/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_1.sh
sudo chmod 755 RRF_STM_3_2_Beta_1.sh
./RRF_STM_3_2_Beta_1.sh
```

This does everything from the manual section below.

## Prepare the Raspberry Pi - Latest Unstable/Beta Builds - Manual Method

Follow the instructions as above but switch to the unstable channel is required. This only needs to be done once. SSH into your SBC and follow the instructions below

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

As we generally lag slightly behind the duet releases, it is suggested to "hold" the duet software. This will allow you to run sudo apt upgrade without having to worry about the duet software getting updated when you don't want it to. This can be achieved by running the following.  
```
sudo apt-mark hold \
    duetsoftwareframework \
    duetcontrolserver \
    duetruntime \
    duetsd \
    duetsoftwareframework \
    duettools \
    duetwebcontrol \
    duetwebserver \
    reprapfirmware
```
The below updating to the specific version functions without having to "unhold" the duet software.  
If you any reason you want to remove the "hold", run the following.  
```
sudo apt-mark unhold \
    duetsoftwareframework \
    duetcontrolserver \
    duetruntime \
    duetsd \
    duetsoftwareframework \
    duettools \
    duetwebcontrol \
    duetwebserver \
    reprapfirmware
```

## Installing Unstable Build 3.2 Beta 3.2

```
sudo apt update
sudo apt install \
    duetsoftwareframework=3.2.0-beta3 \
    duetcontrolserver=3.2.0-beta3 \
    duetruntime=3.2.0-beta3 \
    duetsd=1.1.0 \
    duetsoftwareframework=3.2.0-beta3 \
    duettools=3.2.0-beta3 \
    duetwebcontrol=3.2.0-beta3 \
    duetwebserver=3.2.0-beta3 \
    reprapfirmware=3.2.0-beta3-1
```

## Installing Unstable Build 3.2 Beta 2

```
sudo apt update
sudo apt-get install duetsoftwareframework=3.2.0-beta2 duetcontrolserver=3.2.0-beta2 duetruntime=3.2.0-beta2 duetsd=1.1.0 duetsoftwareframework=3.2.0-beta2 duettools=3.2.0-beta2 duetwebcontrol=3.2.0-beta2 duetwebserver=3.2.0-beta2 reprapfirmware=3.2.0-beta2-1
```

## Installing Unstable Build 3.2 Beta 1

```
sudo apt update
sudo apt-get install duetsoftwareframework=3.2.0-beta1+1 duetcontrolserver=3.2.0-beta1+1 duetsd=1.0.7 duettools=3.2.0-beta1+1 duetwebserver=3.2.0-beta1 duetwebcontrol=3.2.0-beta1+2 reprapfirmware=3.2.0-beta1+1-1 duetruntime=3.2.0-beta1+1
```