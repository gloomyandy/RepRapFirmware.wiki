# Board.txt Configurables

Below is a list of items that can be configured using the /sys/board.txt file.

Anything entered in the board.txt file takes precidence over what is set in the firmware.

|Item Name|Variable|Example|Description|
| :------------- |:-------------| :---------------| :---------------|
|lpc.board|See table below for current list|lpc.board = biquskr_1.4|This sets the correct board pin mapping to load|
|leds.diagnostic|This accepts pin numbers|leds.diagnostic = 1.18|This would set the correct pin for controlling a diagnostic pin|
|stepper.enablePins|This accepts pin numbers|stepper.enablePins = {0.4,0.10,0.19,0.21,4.29}|Sets the driver enable pins in the form 0, 1, 2, 3 and 4|
|stepper.stepPins|This accepts pin numbers|stepper.stepPins = {2.0,2.1,2.2,2.3,2.8}|Sets the driver step pins in the form 0, 1, 2, 3 and 4|
|stepper.directionPins|This accepts pin numbers|stepper.directionPins = { 0.5,0.11,0.20,0.22,2.13}|Sets the driver direction pins in the form 0, 1, 2, 3 and 4|
|stepper.digipotFactor|Factor for converting current to digipot value|stepper.digipotFactor = 113.33|Sets the output current for a built in driver|
|stepper.TmcUartPin|This accepts pin numbers|stepper.TmcUartPin = {1.10,1.9,1.8,1.4,1.1}|Sets the pin numbers used for communications with TMC22XX drivers using a UART interface|
|stepper.numSmartDriver|An integer|stepper.numSmartDriver = 3|Sets the number of TMC22XX drivers installed|
|heat.tempSensePins|This accepts pin numbers|heat.tempSensePins = {0.25,0.23}|Sets the temperature sensors starting with the bed. Accepts a maximum of 3 entries|
|heat.spiTempSensorCSPins|This accepts pin numbers|heat.spiTempSensorCSPins = {1.21, NoPin}|Sets the SPI temperature sensor chip select pin. LPC accepts a maximum of 2 sensors|
|heat.spiTempSensorChannel|0, 1, 2 or 255|heat.spiTempSensorChannel = 255| LPC has three SPI interfaces (two channels 0 and 1 are hardware based - SSP0 and SSP1 channel 2 is software), this selects which SPI channel is used to communicate with the temperature sensor board. Can be set to 255 to indicate no channel to be used|
|atx.powerPin|This accepts pin numbers|atx.powerPin = 2.12|This sets the pin to be used for controlling an ATX power supply|
|atx.powerPinInverted|0 or 1|atx.powerPinInverted = 0|Some ATX power supplies are active low for off and some are active high. This allows that to be set|
|sdCard.internal.spiFrequencyHz|A value in Hz|sdCard.internal.spiFrequencyHz = 4000000|Sets the SPI speed for the internal SD card|
|sdCard.external.csPin|This accepts pin numbers|externalSDCard.csPin|Sets the external SD card chip select pin|
|sdCard.external.cardDetectPin|This accepts pin numbers|externalSDCard.cardDetectPin|Sets the external SD card detect pin|
|sdCard.external.spiFrequencyHz|A value in Hz|sdCard.external.spiFrequencyHz = 4000000|Sets the SPI speed for an external SD card|
|sdCard.external.spiChannel|0, 1, 2 or 255|sdCard.external.spiChannel = 255|this selects which one is used for the external SD card likely to be 0 or possibly 2 (software SPI), can also be set to 255 to indicate no channel is used|
|lcd.lcdCSPin|This accepts pin numbers|lcd.lcdCSPin = 0.16|Sets the LCD chip select pin|
|lcd.lcdBeepPin|This accepts pin numbers|lcd.lcdBeepPin =     1.31|Sets the pin to be used to control the display beeper|
|lcd.encoderPinA|This accepts pin numbers|lcd.encoderPinA =    3.25|Sets the pin for connection A of the encoder|
|lcd.encoderPinB|This accepts pin numbers|lcd.encoderPinB =    3.26|Sets the pin for connection B of the encoder|
|lcd.encoderPinSw|This accepts pin numbers|lcd.encoderPinSw =   1.30|Sets the pin to be used for the encoder click|
|lcd.lcdDCPin|This accepts pin numbers|lcd.lcdDCPin = 2.11|Sets the data control pin (A0)|
|lcd.panelButtonPin|This accepts pin numbers|lcd.panelButtonPin = 2.11|For use when a connected display has an extra button|
|lcd.spiChannel|0, 1, 2 or 255|lcd.spiChannel = 255|LPC has three SPI interfaces (two channels 0 and 1 are hardware based - SSP0 and SSP1 channel 2 is software), this selects which SPI channel is used to communicate with the LCD. Can be set to 255 to indicate no channel to be used|
|softwareSPI.pins|This accepts pin numbers|softwareSPI.pins = {0.15,0.17,0.16}|Sets the software SPI pins in the order SCK, MISO, MOSI|
|SSP0.pins|only the following pins can be used: SCK 0.15/1.20 MISO 0.17/1.23, MOSI 0.18/1.24 and CS 0.16/1.21|SSP0.pins = {0.15,0.17,1.24,0.16}|Sets the pins to be used for SSP0 in the order SCK, MISO, MOSI, CS|
|8266wifi.espDataReadyPin|This accepts pin numbers. One from port 0 or 2 of the MCU should be used|example 8266wifi.espDataReadyPin = 0.28| used to indicate that data is available from the ESP8266|
|8266wifi.lpcTfrReadyPin|This accepts pin numbers|8266wifi.lpcTfrReadyPin = 1.30|This sets the transfer ready pin when connecting an ESP8266|
|8266wifi.espResetPin|This accepts pin numbers|8266wifi.espResetPin = 1.31|This sets the reset pin to use when connecting an ESP8266|
|8266wifi.serialRxTxPins|See table below for RX and TX|8266wifi.serialRxTxPins = {0.2, 0.3}|This sets the pin numbers to use for RX and TX when connecting an ESP8266|
|sbc.lpcTfrReadyPin|This accepts pin numbers. One from port 0 or 2 of the MCU should be used|sbc.lpcTfrReadyPin = 0.28|This sets the transfer ready pin when attaching an SBC|
|serial.aux.rxTxPins|See table below for RX and TX|serial.aux.rxTxPins = {0.2, 0.3}|This sets the pin numbers to use for RX and TX on AUX1. Typically uses UART0|
|serial.aux2.rxTxPins|See table below for RX and TX|serial.aux2.rxTxPins = {0.11, 0.10}|This sets the pin numbers to use for RX and TX on AUX2. Typically uses UART2|
|adc.prefilter.enable|true or false|adc.prefilter.enable = true|This enables or disables the analogue to digital converter filter|
|adc.preFilter.numberSamples|An integer|adc.preFilter.numberSamples = 8|This sets the number of samples to be used to get each value. The larger the value, the smoother the value but lag may also be introduced. The default is 8|
|adc.preFilter.sampleRate|A value in Hz|adc.preFilter.sampleRate = 10000|This sets the analogue to digital converter sample rate in Hz|

## lpc.board Types

Current preprogrammed boards

|Variable|Board|
| :------------- |:-------------|
|azsmzmini|Azsmz Mini|
|azteegx5mini1.1|Azteeg X5 Mini v1.1|
|biquskr_1.1|SKR v1.1|
|biquskr_1.3|SKR v1.3|
|biquskr_1.4|SKR v1.4|
|generic|maps all pins as available by pin number. Not recommended for normal use|
|mbed|For the mbed developer board|
|mkssbase_1.3|MKS Sbase v1.3|
|rearm|ReArm|
|smoothieboard|Smoothieboard|

## UART Useable Pins

There are 4 UARTS and each can use a selection of pins

|UART Number|RX Pins|TX Pins|
| :------------- |:-------------|:-------------|
|UART0|0.2|0.3|
|UART1|0.16, 0.21|0.15, 2.0|
|UART2|0.11, 2.9| 0.10, 2.8|
|UART3|0.1, 0.26, 4.29|0.0, 0.25, 4.28|

.container-lg {
    max-width: 1250px;
}