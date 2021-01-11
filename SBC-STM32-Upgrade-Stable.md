# Updating an SBC - STM32 Specific - Stable Builds

## Automated Method

### Prepare the Raspberry Pi - Latest Stable Build

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2.sh
sudo chmod 755 RRF_STM_3_2.sh
./RRF_STM_3_2.sh
```

This does everything from the manual section below. 

If the updates fail with an error exit status 1, run the following and then rerun the script.  
```
sudo mv /var/lib/dpkg/info/duet* /tmp/
sudo mv /var/lib/dpkg/info/reprapfirmware.* /tmp/
sudo apt-get update
sudo dpkg --configure -a
sudo apt-get install --reinstall duetcontrolserver
```

## Manual Method
### Updating the Raspberry Pi - Latest Unstable/Beta Builds

SSH into your SBC and follow the instructions below
If you've held the packages to prevent updating, run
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
Then run
```
sudo apt update
sudo apt upgrade
```
If you want to rehold the packages, run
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