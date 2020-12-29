# Updating an SBC - STM32 Specific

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

### Updating the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 4

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_4.sh
sudo chmod 755 RRF_STM_3_2_Beta_4.sh
./RRF_STM_3_2_Beta_4.sh
```

This does everything from the manual section below.  

### Updating the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 3.2

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_3.2.sh
sudo chmod 755 RRF_STM_3_2_Beta_3.2.sh
./RRF_STM_3_2_Beta_3.2.sh
```

This does everything from the manual section below.

### Updating the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 2

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_2.sh
sudo chmod 755 RRF_STM_3_2_Beta_2.sh
./RRF_STM_3_2_Beta_2.sh
```

This does everything from the manual section below.

### Updating the Raspberry Pi - Latest Unstable/Beta Builds - 3.2 Beta 1

PCR has very kindly writted a script that can be used.  
To do so, send the following:

```
wget https://raw.githubusercontent.com/P-C-R/LPC-DSF-Install_Script/master/RRF_STM_3_2_Beta_1.sh
sudo chmod 755 RRF_STM_3_2_Beta_1.sh
./RRF_STM_3_2_Beta_1.sh
```

This does everything from the manual section below.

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