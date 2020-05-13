# Board.txt Configurables

Below is a list of items that can be configured using the /sys/board.txt file.

<font size="3">Anything entered in the board.txt file takes precidence over what is set in the firmware.</font>

| Item Name      | Variable       | Example  | Description |
| :------------- |:-------------| :---------------| :---------------|
| lpc.board | see table below for current list | lpc.board=biquskr_1.4 | This sets the correct board pin mapping to load |
| leds.diagnostic | This accepts pin numbers | leds.diagnostic = 1.18 | This would set the correct pin for controlling a diagnostic pin |
| stepper.enablePins | This accepts pin numbers | stepper.enablePins = { 0.4,  0.10, 0.19, 0.21,  4.29} | Sets the driver enable pins in the form X, Y, Z, E0 and E1 |
| stepper.stepPins | This accepts pin numbers | stepper.stepPins = { 2.0,  2.1,  2.2,  2.3,   2.8} | Sets the driver step pins in the form X, Y, Z, E0 and E1 |
| stepper.directionPins | This accepts pin numbers | stepper.directionPins = { 0.5,  0.11, 0.20, 0.22,  2.13} | Sets the driver direction pins in the form X, Y, Z, E0 and E1 |
| stepper.digipotFactor | Factor for converting current to digipot value | stepper.digipotFactor = 113.33 | Sets the output current for a built in driver |
| stepper.TmcUartPin | This accepts pin numbers | ? | ? |
| stepper.numSmartDriver | An integer | stepper.numSmartDriver = 3 | Sets the number of TMC22XX drivers installed |
| heat.tempSensePins | This accepts pin numbers | heat.tempSensePins = {0.25, 0.23} | Sets the temperature sensors starting with the bed. Accepts a maximum of 3 entries |
| heat.spiTempSensorCSPins | This accepts pin numbers | ? | Sets the SPI temperature sensor chip select pin |
| heat.spiTempSensorChannel | ? | ? | ? |
| atx.powerPin | This accepts pin numbers | atx.powerPin = 2.12 | This sets the pin to be used for controlling an ATX power supply |
| atx.powerPinInverted | 0 or 1? | ? | Some ATX power supplies are active low for off and some are active high. This allows that to be set |
| sdCard.internal.spiFrequencyHz | A value in Hz | sdCard.internal.spiFrequencyHz = 4000000 | Sets the SPI speed for the internal SD card |
| sdCard.external.csPin | This accepts pin numbers | externalSDCard.csPin | Sets the external SD card chip select pin |
| sdCard.external.cardDetectPin | This accepts pin numbers | externalSDCard.cardDetectPin | Sets the external SD card detect pin |
| sdCard.external.spiFrequencyHz | A value in Hz | sdCard.external.spiFrequencyHz = 4000000 | Sets the SPI speed for an external SD card |
| sdCard.external.spiChannel | ? | ? | ? |
| lcd.lcdCSPin | This accepts pin numbers | lcd.lcdCSPin =       0.16 | Sets the LCD chip select pin |
| lcd.lcdBeepPin | This accepts pin numbers | lcd.lcdBeepPin =     1.31 | Sets the pin to be used to control the display beeper |
| lcd.encoderPinA | This accepts pin numbers | lcd.encoderPinA =    3.25 | Sets the pin for connection A of the encoder |
| lcd.encoderPinB | This accepts pin numbers | lcd.encoderPinB =    3.26 | Sets the pin for connection B of the encoder |
| lcd.encoderPinSw | This accepts pin numbers | lcd.encoderPinSw =   1.30 | Sets the pin to be used for the encoder click |
| lcd.lcdDCPin | This accepts pin numbers | lcd.lcdDCPin = 2.11 | Sets the data control pin (A0) |
| lcd.panelButtonPin | This accepts pin numbers | lcd.panelButtonPin = 2.11 | For use when a connected display has an extra button |
| lcd.spiChannel | ? | ? | ? |
| softwareSPI.pins | This accepts pin numbers | softwareSPI.pins = = {0.15, 0.17, 0.16} | Sets the software SPI pins in the order SCK, MISO, MOSI |
| SSP0.pins | This accepts pin numbers | SSP0.pins = {0.15, 0.17, 1.24, 0.16} | Sets the pins to be used for SSP0 in the order SCK, MISO, MOSI, CS |
| 8266wifi.espDataReadyPin | This accepts pin numbers |
| 8266wifi.lpcTfrReadyPin | This accepts pin numbers | 8266wifi.lpcTfrReadyPin = 1.30 | This sets the transfer ready pin when connecting an ESP8266 |
| 8266wifi.espResetPin | This accepts pin numbers | 8266wifi.espResetPin = 1.31 | This sets the reset pin to use when connecting an ESP8266 |
| 8266wifi.serialRxTxPins | This accepts pin numbers | 8266wifi.serialRxTxPins = {0.25, 0.23} | This sets the pin numbers to use for RX and TX when connecting an ESP8266 |
| sbc.lpcTfrReadyPin | This accepts pin numbers | sbc.lpcTfrReadyPin = 0.28 | This sets the transfer ready pin when attaching an SBC |
| serial.aux.rxTxPins | This accepts pin numbers |serial.aux.rxTxPins = {0.25, 0.23} | This sets the pin numbers to use for RX and TX on AUX1 |
| serial.aux2.rxTxPins |  This accepts pin numbers | serial.aux2.rxTxPins = {0.25, 0.23} | This sets the pin numbers to use for RX and TX on AUX2 |
| adc.prefilter.enable | true or false | adc.prefilter.enable = true | This enables or disables the analogue to digital converter filter |
| adc.preFilter.numberSamples | ? | ? | This sets the number of samples to be used to get each value |
| adc.preFilter.sampleRate | ? | ? | This sets the analogue to digital converter sample rate |
