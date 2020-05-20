## Enumerated Types
Several enumerated types / constants are declared in the library and can be used as parameters to BME280 functions rather than having to type in the associated number. The types are as follow:

### Sensors
The function [setOversampling()](https://github.com/SV-Zanshin/BME680/wiki/setOversampling()) allows turning off each of the BME680 sensor components individually as well as setting/retrieving the oversampling rates. There are 3 keywords that can be used as parameters: "_TemperatureSensor_", "_HumiditySensor_" and "_PressureSensor_" to indicate which sensor to use.
### Oversampling
The function [setOversampling()](https://github.com/SV-Zanshin/BME680/wiki/setOversampling()) allows oversampling rates to be set for each of the 3 sensing components of the BME280, the keywords that can be used as parameters here are: "_SensorOff_", "_Oversample1_", "_Oversample2_", "_Oversample4_", "_Oversample8_" and "_Oversample16_" to indicate which level of oversampling to use.
### IIR Filters
The [SetIIRFilter()](https://github.com/SV-Zanshin/BME680/wiki/iirFilter()) function allows setting the [IIR filter](https://en.wikipedia.org/wiki/Infinite_impulse_response) value. The keywords that can be used as parameters here are: "_IIROff_", "_IIR2_", "_IIR4_", "_IIR8_", "_IIR16_", "_IIR32_","_IIR64_", and "_IIR128_".
