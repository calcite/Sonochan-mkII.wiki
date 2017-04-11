## Functional description

There are few basic functional blocks inside SMkII which it's user should understand:

* **MCU** (AT32UC3) - runs the USB Audio class and the I2S/Digital audio port
* **Adaptive clock source** - a PLL circuit which provides CLK to all parts of the audio subsystem. CLK frequency is controlled by the MCU, either set as fixed value configured by the user, or in adaptive mode based on the state of the audio buffers (buffers getting full - speed up CLK, buffers getting underrun - slow down CLK, just don't loose a sample)
* **Bi-Directional isolators** - isolate the SMkII from the device under test (**DUT**) connected to the I2S Connector. For CLK signals (Bit-Clock (**BCLK**), Master-Clock (**MCLK**) and Frame-sync (**FSYNC**), the isolators can be set as inputs or outputs. For TX signals they are always outputs, for RX always inputs.
* **Audio codec & Headphone output** - to allow direct listening of the streamed or recorded signal, and audio codec is included on the board. Codec is Clocked from the internal or external MCLK source. User can switch whether codec is playing back the TX or the RX stream.

### Detailed explanation

[[https://github.com/calcite/Sonochan-mkII/blob/master/DOC/drawings/internal_external_schema.png|alt=Detailed schematics]]

1. 