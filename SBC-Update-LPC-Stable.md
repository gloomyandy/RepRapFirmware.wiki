### LPC Specific DSF - Automated Method

LPC User PCR has very kindly writted a script that can be used to install the LPC specific changes to DSF.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_LPC_3_2.sh
sudo chmod 755 RRF_LPC_3_2.sh
./RRF_LPC_3_2.sh
```

This does everything from the manual section below.  
Finally, update the firmware on your LPC board.  

If the updates fail with an error exit status 1, run the following and then rerun the script.  
```
sudo mv /var/lib/dpkg/info/duet* /tmp/
sudo mv /var/lib/dpkg/info/reprapfirmware.* /tmp/
sudo apt-get update
sudo dpkg --configure -a
sudo apt-get install --reinstall duetcontrolserver
```

### LPC Specific DSF - Manual Method

As soon as your Raspberry Pi has established an internet connection, it is recommended to install the latest updates. To do so, connect via SSH (e.g. via PuTTY) to your Raspberry Pi or open a terminal and run

```
sudo apt update
sudo apt upgrade
```

This will install the latest software components and the latest RepRapFirmware version on your Duet 3.

#### Prepare the LPC version of DSF 

Stop the duetcontrolserver and duetwebserver.  
```
sudo systemctl stop duetcontrolserver
sudo systemctl stop duetwebserver
```
Then edit the config.json  
```
sudo nano /opt/dsf/conf/config.json
```
Now change the following lines.
  - SpiBufferSize from 8192 to 3072
  - SpiTransferMode from 0 to 3
  - MaxCodeBufferSize from 356 to 200
  - MaxMessageLength from 4096 to 2560  
  
Now restart duetcontrolserver and duetwebserver   
```
sudo systemctl start duetcontrolserver
sudo systemctl start duetwebserver
```
Finally, update the firmware on your LPC board