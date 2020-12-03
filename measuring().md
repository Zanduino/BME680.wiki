***
**measuring();**  
***
This call returns "true" is the BME680 is currently measuring, otherwise it returns a "false"

***

### Example:

    BME680_Class BME680;  // Instantiate class    
    ...    
    while (!BME680.begin()) {                          // Find on I2C bus
      Serial.println("Error, unable to find BME680."); // Show error message
      delay(5000);                                     // Wait 5 seconds 
    } // of if-then we can't initialize or find the device
    BME680.setOversample(TemperatureSensor,Oversample16); // 16x sampling to temperature
    BME680.setOversample(HumiditySensor,SensorOff); // Don't measure humidity
    BME680.setOversample(PressurSensor,Oversample8); // 8x oversampling for pressure
    uint8 deviceMode = BME680.mode(NormalMode); // Set normal mode
    int32_t temperature,humidity,pressure,gas;
    BME680.getSensorData(temperature,humidity,pressure,gas);
    while (BME680.measuring()) {
       Serial.println("BME680 is busy measuring.");
    } // of while actively measuring
