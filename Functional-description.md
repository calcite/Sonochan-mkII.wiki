There are few basic functional blocks inside SMkII which it's user should understand:

* **MCU** (AT32UC3) - runs the USB Audio class and configuration endpoints and the I2S/Digital audio port
* **Adaptive clock source** - a PLL circuit which provides CLK to all parts of the audio subsystem. CLK frequency is controlled by the MCU, either set as fixed value configured by the user, or in adaptive mode based on the state of the audio buffers (buffers getting full - speed up CLK, buffers getting underrun - slow down CLK, just don't loose a sample)
* **Bi-Directional isolators** - galvanically isolate the SMkII from the device under test (**DUT**) connected to the I2S Connector. For CLK signals (Bit-Clock (**BCLK**), Master-Clock (**MCLK**) and Frame-sync (**FSYNC**), the isolators can be set as inputs or outputs or put into high impedance (Hi-Z). [Utility signals](#utility-signals) are also bi-directional or Hi-Z. For TX signal it can be only output or Hi-Z, for RX always input or Hi-Z. 
* **Audio codec & Headphone output** - to allow direct listening of the streamed or recorded signal, and audio codec is included on the board. Codec is Clocked from the internal or external MCLK source. User can switch whether codec is playing back the TX or the RX stream.

### Detailed explanation

[[https://github.com/calcite/Sonochan-mkII/blob/master/DOC/drawings/internal_external_schema.png|alt=Detailed schematics]]

1. **USB Connector** - USB Mini B type connector. SMkII is a USB HiSpeed device.
2. **Codec TX/RX switch** - this switch selects source (TX stream or RX stream) for the Headphone output
3. **I2S Reset** - the button drives the I2S Reset [utility signal](#utility-signals). LED indicates direction of the I2S signal (Red-In, Green-Out, Off-HiZ)
4. **Error** - error LED indicates when SMkII enters and error-state. Error message is usually displayed on the LCD. SMkII doesn't perform any actions when in error state and cannot be re-configured until reset. 
5. **Mute** - the button drives the Mute [utility signal](#utility-signals). LED indicates direction of the I2S signal (Red-In, Green-Out, Off-HiZ)
6. **TX** - LED indicates data traffic on the TX channel. TX is always Output or HiZ, therefore LED is always green or off. 
7. **RX** - LED indicates data traffic on the RX channel. RX is always Input or HiZ, therefore LED is always red or off.
8. **MCLK Dir** - LED indicated direction of the MCLK pin on the I2S connector ((Red-In, Green-Out, Off-HiZ/Disabled). Note that SMkII doesn't need MCLK for it's basic operation, it's only useful when DUT requires it.
9. **BCLK Dir** - LED indicated direction of the BCLK pin on the I2S connector (Red-In, Green-Out, Off-HiZ/Disabled)
10. **FSYNC Dir** - LED indicated direction of the FSYNC pin on the I2S connector (Red-In, Green-Out, Off-HiZ/Disabled)
11. **Reset** - this button performs manual SMkII reset. It's equivalent to a power re-connect. All configured settings which were not saved into persistent memory (EEPROM) will be lost. Settings stored in the persistent memory are re-loaded.
12. **I2S Connector** - 14 pin connector providing I2S signals, [utility signals](#utility-signals) and external power.
13. **Connector power control** - LED indicator and switch selecting internal or external power supply for circuits outside the isolated scope. *As a rule of the thumb, the indicator must always be ON for proper operation.* Detailed explanation is provided in section [Isolated inputs/outputs](#isolated-inputsoutputs)
14. **Volume control** - allows adjustment of headphone output volume in range -79 to 0 dB
15. **Headphone output** - stereo output with headphone driver for quick check of the test signals. RX/TX switch (2.) can be used to select source of this signal.

### Status LCD description

[[https://github.com/calcite/Sonochan-mkII/blob/master/DOC/drawings/lcd_schema.png|alt=LCD description]]

1. **Logical number of the SMkII unit** - this number is configurable via the configuration tool. See [detailed description below](#multiunit-use-with-logical-numbering).
2. **Firmware version** - version of the FW loaded onto SMkII
3. **PLL Mode** - as explained [above](#functional-description), SMkII can operate it's internal clock in two basic modes - *Fixed* and *Auto* (Adaptive). This line indicates which mode is used currently.
4. **Sampling frequency** - sampling frequency of the currently played audio stream. This value is equal to the FSYNC frequency of the I2S interface. *Sampling frequency cannot be set in configuration settings, it's dependent on the frequency used by the audio editor/playback tool or OS audio path setting.*
5. **Bit clock multiplier** - information on the multiplier used to produce bit clock (BCLK) frequency from the sampling frequency. The multiplier value can be set in the configuration settings.
6. **Master clock value** - information on the MCLK frequency used internally by the SMkII. This number can change slightly during audio playback if PLL operates in adaptive mode. This number also changes when sampling frequency is changed in the audio editor. In case SMkII operates as I2S slave and allows MCLK input from DUT, it's better to ignore this value as it **DOES NOT REPRESENT** the actual frequency of the MCLK signal obtained from the DUT.
7. **Headphone volume** - indicator of the headphone volume in dB 

### I2S Connector description

I2S connector is a standard 14pin 2.54mm pitch connector with following pinout:

[[https://github.com/calcite/Sonochan-mkII/blob/master/PRODUCTION_DATA/stickers/i2s_connector_description.png]]

Usual ribbon cables can be used to connect SMkII to various DUT. Maximum allowed cable length depends greatly on the DUT's I2S I/O and used BCLK/MCLK frequencies, but generally speaking lengths of 15~20 cm worked for most measurements so far.

For connecting two SMkII against each other, a TX/RX wires must be crossed on the ribbon.

### Isolated inputs/outputs

As SMkII input/output signals are galvanically isolated, it's necessary to provide 3.3V (min 2.7V, max 5,5V) power for the isolated part of the circuit. For fully isolated operation, this power needs to be drawn from the DUT. 

In case DUT doesn't provide power, it's possible to power the isolated circuit from SMkII internal power source and the GND and 3.3V power line become galvanically connected to DUT. In this case the isolation is no longer achieved and it's possible to experience ground loops or USB-related GND noise, depending on the DUT's own circuitry and power source. 

### Multi-unit use with logical numbering

Several SMkIIs can be connected to the same PC to create a multi-channel measurement setup. In such setup, it's possible to run each SMkII with different configuration settings (e.g. one as I2S Master and second as I2S slave) but still in the same multi-channel audio editor. 

To be able to distinguish between individual units for both configuration and also channel assignment in the audio editor, each unit must be assigned an unique number. This number can be assigned in the configuration tool. 

It's expected that the initial assignment of id number will be done when only one SMkII is connected to the PC at a time.

### Utility signals

Apart from the usual I2S signals, SMkII provides several additional signals which can be useful for controlling DUT or being controlled by DUT. 

They are however not important for basic I2S signal input/output operation and thus can be safely ignored if there is no use for them in the measurement system. In such case, just make sure those signals are set to Hi-Z in the configuration settings.

#### I2S Reset

Typically it's used to drive a RST pin in the DUT Codec IC. Can be set as input or output or HiZ.

##### I2S Reset as input
Detects high-level pulse. When pulse is detected on the I2S Connector's reset pin, it sets the internal I2S Peripheral and also the internal Codec to the default state, overwriting the configuration settings. As it's overrides the pin configurations as well, this condition is detected by having all I2S pins (TX, RX, MCLK, BCLK, FSYNC) set to HiZ.
Content of the EEPROM is not overwritten, so the device can be put back to the configured state by pressing the "Reset" (not I2S Reset) button.

##### I2S Reset as output
Upon detection of I2S Reset button press or I2S Reset event from the configuration tool it performs the same reset operation as in the [above case](#i2s-reset-as-input), and additionally sends a short high-level pulse on the I2S Connector's reset pin.

##### I2S Reset as HiZ
Upon detection of I2S Reset button press or I2S Reset event from the configuration tool it performs the same reset operation as in the [above case](#i2s-reset-as-input). Does neither detect nor send pulse on the I2S Connector's reset pin.

##### Additional function of the I2S Reset button
Short press of the I2S Reset button can dismiss an error message displayed on the LCD.

#### Mute

Typically it's used to drive a Mute pin on Codec IC's. Can be set as input or output or HiZ

##### Mute as Input
Detects rising edge on the I2S Connector's Mute pin or press of the Mute button or Mute event from the configuration tool. Upon detection, it sets TX signal to LOW level, which is equivalent of streaming zeros (=silence).

##### Mute as Output
Detects press of the Mute button or Mute event from the configuration tool. Upon detection, it sets TX signal to low level, which is equivalent of streaming zeros (=silence) and additionally sets the I2S Connector's Mute pin to HIGH level.

##### Mute as HiZ
Detects press of the Mute button or Mute event from the configuration tool. Upon detection, it sets TX signal to low level, which is equivalent of streaming zeros (=silence). It neither detects nor changes state of the I2S Connector's Mute pin, which stays in HiZ.


