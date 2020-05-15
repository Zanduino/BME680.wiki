***
| begin() call  | Description |
| ------------- | ------------- |
| _[success=]_  **begin();**| Use I2C communications and auto-search for first BME680  |
| _[success=]_  **begin(** [I2CSpeed] **);**| Use I2C communications and the specified speed (see below for values)  |
| _[success=]_  **begin(** [I2CSpeed] , I2CAddress **);**| Use I2C communications with specific address |
| _[success=]_  **begin(** _I2CAddress_ **);**| Use I2C communications when value is 0x76 or 0x77    |
| _[success=]_  **begin(** _SS_ **);**| Use hardware SPI  |
| _[success=]_  **begin(** _SS_ , _MISO_ , _MOSI_ , _SCK_ **);**| Use software SPI  |
***
This function initializes the BME680 device using one of the 3 available protocols:
1. **I2C**  
By default the I2C address of the BME680 is hard-wired to 0x76 or 0x77. When called with no argument, the library will search the 2 possible I2C addresses until it finds a BME680. If given a single argument with a value of 0x76 or 0x77 that will be used as the I2C address to be used. If one argument is used and it is an unsigned 32 bit integer (uint32_t) then it used as the I2C speed.
2. **Hardware SPI**  
When called with just one parameter it will use hardware SPI and the pin parameter passed in is the SS pin, or "Slave Select" pin. This parameter must be an unsigned small integer, and pins 0x76 or 0x77 cannot be used, if present; as these two values are used to specify the I2C address when using the I2C communications protocol described above.
3. **Software SPI**  
When called with 4 parameters then software SPI is used and the 4 pins are assigned accordingly.

The function has an optional return value which is TRUE when the device has been located and initialized, otherwise a FALSE will be returned.

The I2C bus defaults to the slowest speed, 100KHz. The Bosch sensor can go much faster if desired, specify one of the following Constants in the optional I2CSpeed parameter.

<table>
<th>Constant</th>
<th>Speed</th>
<tr>
 <td>I2C_STANDARD_MODE</td>
 <td>100KHz</td>
</tr>
<tr>
 <td>I2C_FAST_MODE</td>
 <td>400KHz</td>
</tr>
<tr>
 <td>I2C_FAST_MODE_PLUS</td>
 <td>1MHz</td>
</tr>
<tr>
 <td>I2C_HIGH_SPEED_MODE</td>
 <td>3.4MHz</td>
</tr>
</table>
***

### Example:

    BME280_Class BME680;  // Instantiate class    
    ...    
    while (!BME680.begin(I2C_FAST_MODE_PLUS)) {        // Find on I2C bus
      Serial.println("Error, unable to find BME680."); // Show error message
      delay(5000);                                     // Wait 5 seconds 
    } // of if-then we can't initialize or find the device
