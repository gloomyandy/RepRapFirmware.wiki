# Frequently Asked Questions

## Can I use the BTT wifi chip or am ESP-01 (non RRF version?  
No. It doesn't have the right type of pins available (RRF uses SPI). There also isn't enough ram.  

## Can I use the wifi header on the SKR 1.4 and SKR Pro?  
No. It doesn't have SPI available, which is used by RRF for the wifi connection.

## Can I use the pi header on the GTR to connect an SBC?  
No. It doesn't have SPI available, which is used to connect to an SBC.  