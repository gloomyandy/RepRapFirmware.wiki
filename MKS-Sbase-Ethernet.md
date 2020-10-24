# MKS Sbase v1.3

This is only supported up to RRF version 3.1.1-14. There will be no further releases that support the onboard ethernet port.  
Choose the correct corresponding firmware (firmware-eth-notmc.bin) from [here](https://github.com/gloomyandy/RepRapFirmware/releases). Remember to rename it to firmware.bin

## Ethernet

This is a fairly easy task as the MKS Sbase v1.3 has an on-board ethernet port.

### Prepare the SD Card

Follow the instructions on [Getting Started with RRF3](https://github.com/gloomyandy/RepRapFirmware/wiki/Getting-Started---RRF3)

### Board.txt file

You will also need a board.txt file in the sys folder. Below are the contents that should be used.

```
//Config for MKS Sbase v1.3
lpc.board = mkssbase_1.3
//Other pins/settings
adc.prefilter.enable = true
```

### Final Setup

Once connected, power up the MKS board using 12-24v and connect to the USB port on the board. Using a program such as YAT or pronterface, connect to the board. Then type in the following

```
M552 S1 P0.0.0.0
```

The "P0.0.0.0" signifies that the board will try and obtain an IP address from your router.
If you want to give it a static IP address, replave the 0.0.0.0 with the IP address you want to use e.g. M552 S1 P192.168.1.30
The final thing to do is add the line “M552 S1 P0.0.0.0” (or replace the 0.0.0.0 with your static IP address) to your config file. This can be done through the web interface. This just ensures that the ethernet connection is started at start up.