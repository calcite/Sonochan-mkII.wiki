Apart from the usual I2S signals, SMkII provides several additional signals which can be useful for controlling DUT or being controlled by DUT. 

They are however not important for basic I2S signal input/output operation and thus can be safely ignored if there is no use for them in the measurement system. In such case, just make sure those signals are set to Hi-Z in the configuration settings.

## I2S Reset

Typically it's used to drive a RST pin in the DUT Codec IC. Can be set as input or output or HiZ.

### I2S Reset as Input
Detects high-level pulse. When pulse is detected on the I2S Connector's reset pin, it sets the internal I2S Peripheral and also the internal Codec to the default state, overwriting the configuration settings. As it's overrides the pin configurations as well, this condition is detected by having all I2S pins (TX, RX, MCLK, BCLK, FSYNC) set to HiZ.
Content of the EEPROM is not overwritten, so the device can be put back to the configured state by pressing the "Reset" (not I2S Reset) button.

### I2S Reset as Output
Upon detection of I2S Reset button press or I2S Reset event from the configuration tool it performs the same reset operation as in the [above case](#i2s-reset-as-input), and additionally sends a short high-level pulse on the I2S Connector's reset pin.

### I2S Reset as HiZ
Upon detection of I2S Reset button press or I2S Reset event from the configuration tool it performs the same reset operation as in the [above case](#i2s-reset-as-input). Does neither detect nor send pulse on the I2S Connector's reset pin.

### Additional function of the I2S Reset button
Short press of the I2S Reset button can dismiss an error message displayed on the LCD.

## Mute

Typically it's used to drive a Mute pin on Codec IC's. Can be set as input or output or HiZ

### Mute as Input
Detects rising edge on the I2S Connector's Mute pin or press of the Mute button or Mute event from the configuration tool. Upon detection, it sets TX signal to LOW level, which is equivalent of streaming zeros (=silence).

### Mute as Output
Detects press of the Mute button or Mute event from the configuration tool. Upon detection, it sets TX signal to low level, which is equivalent of streaming zeros (=silence) and additionally sets the I2S Connector's Mute pin to HIGH level.

### Mute as HiZ
Detects press of the Mute button or Mute event from the configuration tool. Upon detection, it sets TX signal to low level, which is equivalent of streaming zeros (=silence). It neither detects nor changes state of the I2S Connector's Mute pin, which stays in HiZ.
