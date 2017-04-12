## Functional description

There are few basic functional blocks inside SMkII which it's user should understand:

* **MCU** (AT32UC3) - runs the USB Audio class and the I2S/Digital audio port
* **Adaptive clock source** - a PLL circuit which provides CLK to all parts of the audio subsystem. CLK frequency is controlled by the MCU, either set as fixed value configured by the user, or in adaptive mode based on the state of the audio buffers (buffers getting full - speed up CLK, buffers getting underrun - slow down CLK, just don't loose a sample)
* **Bi-Directional isolators** - isolate the SMkII from the device under test (**DUT**) connected to the I2S Connector. For CLK signals (Bit-Clock (**BCLK**), Master-Clock (**MCLK**) and Frame-sync (**FSYNC**), the isolators can be set as inputs or outputs. For TX signals they are always outputs, for RX always inputs.
* **Audio codec & Headphone output** - to allow direct listening of the streamed or recorded signal, and audio codec is included on the board. Codec is Clocked from the internal or external MCLK source. User can switch whether codec is playing back the TX or the RX stream.

### Detailed explanation

[[https://github.com/calcite/Sonochan-mkII/blob/master/DOC/drawings/internal_external_schema.png|alt=Detailed schematics]]

1. **USB Connector** - USB Mini B type connector. SMkII is a USB HiSpeed device.
2. **Codec TX/RX switch** - this switch selects source (TX stream or RX stream) for the Headphone output
3. **I2S Reset** - the button drives the I2S Reset [special signal](#special-signals). LED indicates direction of the I2S signal (Red-In, Green-Out, Off - disabled)
4. **Error** - error LED indicates when SMkII enters and error-state. Error messagke is usually displayed on the LCD. SMkII doesn't perform any actions when in error state and cannot be re-configured until reset. 
5. **Mute** - the button drives the Mute [special signal](#special-signals). LED indicates direction of the I2S signal (Red-In, Green-Out, Off - disabled)
6. **TX** - LED indicates data traffic on the TX channel. TX is always Output, therefore LED is always green. 
7. **RX** - LED indicates data traffic on the RX channel. RX is always Input, therefore LED is always red.
8. **MCLK Dir** - LED indicated direction of the Master Clock (MCLK) pin on the I2S connector (Red-In, Green-Out, Off - disabled). Note that SMkII doesn't need MCLK for it's basic operation, it's only useful when DUT requires it.
9. **BCLK Dir** - LED indicated direction of the Bit Clock (BCLK) pin on the I2S connector (Red-In, Green-Out, Off - disabled)
10. **FSYNC Dir** - LED indicated direction of the Frame Sync (FSYNC) pin on the I2S connector (Red-In, Green-Out, Off - disabled)
11. **Reset** - this button performs manual SMkII reset. It's equivalent to a power re-connect. All configured settings which were not saved into persistent memory (EEPROM) will be lost. Settings stored in the persistent memory are re-loaded.
12. **I2S Connector** - 14 pin connector providing I2S signals, [special signals](#special-signals) and external power.
13. **Connector power control** - LED indicator and switch selecting internal or external power supply for circuits outside the isolated scope. *As a rule of the thumb, the indicator must always be ON for proper operation.* Detailed explanation is provided in section [Isolated inputs/outputs](#isolated-inputsoutputs)

### Special signals

Apart from the usual I2S signals, SMkII provides several additional signals which can be useful for controlling DUT. They are however not important for basic I2S signal input/output and can be safely ignored if there is no use for them in the measurement system. Those signals are:

* **I2S Reset** - Typically it's used to drive a RST pin in the DUT Codec IC. Can be set as input or output. In case of input, signal level change has no effect on SMkII function, but can be read out using the control utility.
* **Mute** - Typically it's used to drive a Mute pin on Codec IC's. Can be set as input or output. In case of input, signal level change has no effect on SMkII function, but can be read out using the control utility.

### Isolated inputs/outputs
As SMkII input/output signals are galvanically isolated, it's necessary to provide 3.3V power for the isolated part of the circuit. For fully isolated operation, this power needs to be drawn from the DUT. 
In case DUT doesn't provide power, it's possible to power the isolated circuit from SMkII internal power source and the GND and 3.3V power line become connected to DUT. In this case the isolation is no longer achieved and it's possible to experience ground loops or USB-related GND noise, depending on the DUT's own circuitry and power source.