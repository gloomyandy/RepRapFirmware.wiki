## Updating a working SBC - LPC Specific - Unstable/Beta Builds

### LPC Specific DSF - Automated Method - 3.2 RC 2

PCR has very kindly writted a script that can be used to update the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_LPC_3_2_RC_2.sh
sudo chmod 755 RRF_LPC_3_2_RC_2.sh
./RRF_LPC_3_2_RC_2.sh
```

This does everything from the manual section below.    
Finally, update the firmware on your LPC board.

### LPC Specific DSF - Automated Method - 3.2 Beta 4

PCR has very kindly writted a script that can be used to update the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/jaysuk/LPC-DSF-Install_Script/master/RRF_LPC_3_2_Beta_4.sh
sudo chmod 755 RRF_LPC_3_2_Beta_4.sh
./RRF_LPC_3_2_Beta_4.sh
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

### Manual Method - Latest Beta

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
Change "SpiBufferSize": from 8192 to 3072.  
Change "SpiTransferMode": from 0 to 3.
change "MaxMessageLength" from 4096 to 2560.  
Change "MaxCodeBufferSize" from 256 to 200.  

Press ctrl+x and then type "y" then enter.

Then type in
```
sudo systemctl Start duetcontrolserver
```

Thats it, all done.

### Manual Method - 3.2 Beta 1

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
sudo apt-get install duetsoftwareframework=3.2.0-beta1+1 duetcontrolserver=3.2.0-beta1+1 duetsd=1.0.7 duettools=3.2.0-beta1+1 duetwebserver=3.2.0-beta1 duetwebcontrol=3.2.0-beta1+2 reprapfirmware=3.2.0-beta1+1-1 duetruntime=3.2.0-beta1+1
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