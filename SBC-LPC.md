# Preparing an SBC - LPC Specific

A Raspberry Pi 3/3+/4 is recommended (Raspberry Pi Zero and lower than a 3 (i.e. the original and 2b) are not supported)

## Prepare the Raspberry Pi - These instructions should only be used with RRF3.01-RC6 onwards

DuetPi is the official Debian image based on Raspbian that is customised for the Duet 3. If you are not very familiar with the Raspberry Pi, it is strongly recommended to use it instead of the stock Raspbian image.

There are two versions of DuetPi available, one with and another one without GUI:

* [DuetPi Lite](https://pkg.duet3d.com/DuetPi-lite.zip) without GUI
* [DuetPi](https://pkg.duet3d.com/DuetPi.zip) with GUI

These versions are targeted at ARMv7 processors like the Raspberry Pi 3 or 4.

Once downloaded, use a flashing application like Win32DiskImager or baleanaEtcher. You can follow the [official Raspberry Pi instructions](https://www.raspberrypi.org/documentation/installation/installing-images/) for further details.

When the image of your choice has been flashed, the Duet 3 can be connected to via the hostname "duet3". It comes preconfigured with mDNS enabled (via avahi), SSH activated and the standard credentials "pi" and "raspberry". To set up WiFi, you can edit "wpa_supplicant.conf" on the SD card (first partition).

### LPC Specific DSF - Automated Method

LPC User PCR has very kindly writted a script that can be used to install the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/LPC_DSF_install.sh
sudo chmod 755 LPC_DSF_install.sh 
./LPC_DSF_install.sh
```

This does everything from the manual section below.  
Thats the SBC prepared and ready.

### LPC Specific DSF - Manual Method

As soon as your Raspberry Pi has established an internet connection, it is recommended to install the latest updates. To do so, connect via SSH (e.g. via PuTTY) to your Raspberry Pi or open a terminal and run

```
sudo apt update
sudo apt upgrade
```

This will install the latest software components and the latest RepRapFirmware version on your Duet 3.

#### Now switch to the unstable branch

```
wget -q https://pkg.duet3d.com/duet3d.gpg
wget -q https://pkg.duet3d.com/duet3d-unstable.list
sudo mv duet3d.gpg /etc/apt/trusted.gpg.d/
sudo mv duet3d-unstable.list /etc/apt/sources.list.d/duet3d-unstable.list
sudo chown root:root /etc/apt/trusted.gpg.d/duet3d.gpg
sudo chown root:root /etc/apt/sources.list.d/duet3d-unstable.list
sudo rm /etc/apt/sources.list.d/duet3d.list
```

Once this is done, you can install HTTPS support for APT, update the package feeds, and install the DSF bundle:

```
sudo apt-get install apt-transport-https
sudo apt-get update
sudo apt-get install duetsoftwareframework
```

#### Prepare the LPC version of DSF 

Follow [these](https://edi.wang/post/2019/9/29/setup-net-core-30-runtime-and-sdk-on-raspberry-pi-4) instructions to install dotnetcore on the raspberry pi.

Install Git

```
sudo apt install git
```

Git Clone the LPC version of DSF

```
git clone https://github.com/gloomyandy/DuetSoftwareFramework.git
```

Then run

```
cd DuetSoftwareFramework/src/DuetControlServer
dotnet publish -r linux-arm -c Debug -o /opt/dsf/bin DuetControlServer.csproj
```

Now you have installed Duet Software Framework, but none of the services has been started yet. As a first step, it is important to start the main application of DSF called Duet Control Server.

```
sudo systemctl start duetcontrolserver
```

To make it start automatically on boot, run

```
sudo systemctl enable duetcontrolserver
```

#### Duet Web Server

Once DCS has been started, you can start the web server which provides the web interface. This can be achieved by running

```
sudo systemctl start duetwebserver
```

Once it has been started, you can make it start on boot as well by running

```
sudo systemctl enable duetwebserver
```