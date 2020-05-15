***
_[success=]_  **begin([I2CSpeed]);**                   // for I2C and any address  
_[success=]_  **begin([I2CSpeed],I2CAddress);**        // for I2C and a specific address (for 2 devices)  
_[success=]_  **begin(**_I2CAddress_**);**             // for I2C when using address 0x76 or 0x77    
_[success=]_  **begin(**_SS_**);**                     // SS (Slave Select) Pin for HW SPI  (except 0x76 and 0x77)  
_[success=]_  **begin(**_SS_,_MISO_,_MOSI_,_SCK_**);** // SW SPI    
***
This function initializes the BME680 device using one of the 3 available protocols:
1. **I2C**  
By default the I2C address of the BME680 is hard-wired to 0x76 or 0x77 although the address might something completely different when using an I2C expander. The library will search all possible I2C addresses until it finds the first BME680 and will use that device when called with no argument. If given a single argument with a value of 0x76 or 0x77 that will be the I2C address checked, if the value is not one of those two the argument is assumed to be the I2C speed.
2. **Hardware SPI**  
When called with just one parameter it will use hardware SPI and the pin parameter passed in is the SS pin, or "Slave Select" pin. This parameter must be an unsigned small integer.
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
