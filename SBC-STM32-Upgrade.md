# Updating an SBC - STM32 Specific

## Update the Raspberry Pi - Latest Unstable/Beta Builds

SSH into your SBC and follow the instructions below

```
sudo apt update
sudo apt upgrade
```

## Roll back the Raspberry Pi - Unstable/Beta to Build 3.2 Beta 2

Follow the instructions as above but switch to the unstable channel if required.  
Downgrade the firmware on the STM32 board first.  
SSH into your SBC and follow the instructions below

```
sudo apt update
sudo apt-get install duetsoftwareframework=3.2.0-beta2 duetcontrolserver=3.2.0-beta2 duetruntime=3.2.0-beta2 duetsd=1.1.0 duetsoftwareframework=3.2.0 duettools=3.2.0-beta2 duetwebcontrol=3.2.0-beta2 duetwebserver=3.2.0-beta2 reprapfirmware=3.2.0-beta2-1
```

## Roll back the Raspberry Pi - Unstable/Beta to Build 3.2 Beta 1

Follow the instructions as above but switch to the unstable channel if required.  
Downgrade the firmware on the STM32 board first.  
SSH into your SBC and follow the instructions below

```
sudo apt update
sudo apt-get install duetsoftwareframework=3.2.0-beta1+1 duetcontrolserver=3.2.0-beta1+1 duetsd=1.0.7 duettools=3.2.0-beta1+1 duetwebserver=3.2.0-beta1 duetwebcontrol=3.2.0-beta1+2 reprapfirmware=3.2.0-beta1+1-1 duetruntime=3.2.0-beta1+1
```