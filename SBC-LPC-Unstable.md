# Preparing an SBC - LPC Specific - Unstable/Beta Builds

A Raspberry Pi 3/3+/4 is recommended (Raspberry Pi Zero and lower than a 3 (i.e. the original and 2b) are not supported)

## Prepare the Raspberry Pi - These instructions should only be used with RRF3.01-RC6 onwards

DuetPi is the official Debian image based on Raspbian that is customised for the Duet 3. If you are not very familiar with the Raspberry Pi, it is strongly recommended to use it instead of the stock Raspbian image.

There are two versions of DuetPi available, one with and another one without GUI:

* [DuetPi Lite](https://pkg.duet3d.com/DuetPi-lite.zip) without GUI
* [DuetPi](https://pkg.duet3d.com/DuetPi.zip) with GUI

These versions are targeted at ARMv7 processors like the Raspberry Pi 3 or 4.

Once downloaded, use a flashing application like Win32DiskImager or baleanaEtcher. You can follow the [official Raspberry Pi instructions](https://www.raspberrypi.org/documentation/installation/installing-images/) for further details.

When the image of your choice has been flashed, the Duet 3 can be connected to via the hostname "duet3". It comes preconfigured with mDNS enabled (via avahi), SSH activated (on the lite version only) and the standard credentials "pi" and "raspberry". To set up WiFi, you can edit "wpa_supplicant.conf" on the SD card (first partition).  

If you want to enable SSH on the DuetPi with GUI image, SSH can be enabled by placing a file named ssh, without any extension, onto the boot partition of the SD card from another computer. When the Pi boots, it looks for the ssh file. If it is found, SSH is enabled and the file is deleted. The content of the file does not matter; it could contain text, or nothing at all.

### LPC Specific DSF - Automated Method - 3.2 Beta 1

PCR has very kindly writted a script that can be used to update the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_LPC_3_2_Beta_1.sh
sudo chmod 755 RRF_LPC_3_2_Beta_1.sh
./RRF_LPC_3_2_Beta_1.sh
```

This does everything from the manual section below.  
Finally, update the firmware on your LPC board.

### LPC Specific DSF - Automated Method - 3.2 Beta 2

PCR has very kindly writted a script that can be used to update the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_LPC_3_2_Beta_2.sh
sudo chmod 755 RRF_LPC_3_2_Beta_2.sh
./RRF_LPC_3_2_Beta_2.sh
```

This does everything from the manual section below.  
Finally, update the firmware on your LPC board.

### LPC Specific DSF - Automated Method - 3.2 Beta 3.2

PCR has very kindly writted a script that can be used to update the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_LPC_3_2_Beta_3.2.sh
sudo chmod 755 RRF_LPC_3_2_Beta_3.2.sh
./RRF_LPC_3_2_Beta_3.2.sh
```

This does everything from the manual section below.  
Finally, update the firmware on your LPC board.

### LPC Specific DSF - Manual Method - Up to 3.2 Beta 1

Switch to the unstable branch as follows.  
```
wget -q https://pkg.duet3d.com/duet3d.gpg
wget -q https://pkg.duet3d.com/duet3d-unstable.list
sudo mv duet3d.gpg /etc/apt/trusted.gpg.d/
sudo mv duet3d-unstable.list /etc/apt/sources.list.d/duet3d-unstable.list
sudo chown root:root /etc/apt/trusted.gpg.d/duet3d.gpg
sudo chown root:root /etc/apt/sources.list.d/duet3d-unstable.list
sudo rm /etc/apt/sources.list.d/duet3d.list
sudo apt update
sudo apt upgrade
```

If you are asked whether to keep your config.json or overwrite it, choose to overwrite it.

Now make some LPC specific changes  
```
sudo systemctl stop duetcontrolserver
sudo nano /opt/dsf/conf/config.json
```
Change "SpiBufferSize": from 8192 to 4096.  
Change "SpiTransferMode": from 0 to 3.

Press ctrl+x and then type "y" then enter.

Then type in
```
sudo systemctl Start duetcontrolserver
```

Thats it, all done.

### LPC Specific DSF - Manual Method - From 3.2 Beta 2

Switch to the unstable branch as follows.  
```
wget -q https://pkg.duet3d.com/duet3d.gpg
wget -q https://pkg.duet3d.com/duet3d-unstable.list
sudo mv duet3d.gpg /etc/apt/trusted.gpg.d/
sudo mv duet3d-unstable.list /etc/apt/sources.list.d/duet3d-unstable.list
sudo chown root:root /etc/apt/trusted.gpg.d/duet3d.gpg
sudo chown root:root /etc/apt/sources.list.d/duet3d-unstable.list
sudo rm /etc/apt/sources.list.d/duet3d.list
sudo apt update
sudo apt upgrade
```

If you are asked whether to keep your config.json or overwrite it, choose to overwrite it.

Now make some LPC specific changes  
```
sudo systemctl stop duetcontrolserver
sudo nano /opt/dsf/conf/config.json
```
Change "SpiBufferSize": from 8192 to 3092.  
Change "SpiTransferMode": from 0 to 3.

Press ctrl+x and then type "y" then enter.

Then type in
```
sudo systemctl Start duetcontrolserver
```

Thats it, all done.