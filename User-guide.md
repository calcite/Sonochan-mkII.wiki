## Connecting Sonochan Mk.II

SMkII can be simply plugged into a PC. It's recognized as a standard USB Audio Class 1 device with name Sonochan mkII #XX, where XX is a logical number of the unit (default is OO).

Connecting SMkII to device under test (DUT) should be equally simple, just connect the ribbon cable to the SMkII's I2S Connector. Make sure the "Connector Power" indicator [[#13|Functional description#detailed-explanation]] is active by either proving external power supply from the DUT, or by bypassing the isolation using the Connector Power switch.

## Configuring Sonochan Mk.II

An universal configuration utility called *ConCon* is used to configure SMkII. Currently, this tool is only supporting command-line interface, which allows downloading and retrieving configuration to and from SMkII in the form of self-documented text configuration files.

### Reading existing configuration from SMkII to a file

### Downloading new configuration from a file to SMkII

#### Configuration persistence

## Audio playback and recording

## Multi-unit use with logical numbering

Several SMkIIs can be connected to the same PC to create a multi-channel measurement setup. In such setup, it's possible to run each SMkII with different configuration settings (e.g. one as I2S Master and second as I2S slave) but still in the same multi-channel audio editor. 

To be able to distinguish between individual units for both configuration and also channel assignment in the audio editor, each unit must be assigned an unique number. This number can be assigned in the configuration tool. 

It's expected that the initial assignment of id number will be done when only one SMkII is connected to the PC at a time.
