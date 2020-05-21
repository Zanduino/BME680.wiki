*Arduino* sketch to read and display measurements from 2 Bosch BME680 sensors on the I2C bus using the processor's I2C pins and the library uses the Arduino's standard [I2C library](https://www.arduino.cc/en/Reference/Wire).  Example added in Version v1.0.5 of the library.

## Compatibility
No special processor-dependent calls are used and thus this sketch should run on any of the Arduino systems. The serial port speed defaults to 115200 baud. The 2 I2C wires/pins (_SDA_ and _SCL_) are in different locations dependent upon the processor or Arduino board in use and the example board shown above is for an Arduino Micro. The library has been tested on an Arduino Micro, Arduino ATMega 2560 and an Arduino UNO.

<img src="https://github.com/SV-Zanshin/BME680/blob/master/Images/TwoBME680.jpg" align="center" width="100%"/> 

Breadboard example above using an [Arduino Micro](https://store.arduino.cc/arduino-micro), an [Adafruit 4-channel I2C-Safe Bi-directional logic level converter](https://www.adafruit.com/product/757) and two [Sparkfun BME680 Breakout boards](https://www.sparkfun.com/products/16466). Since the Arduino Micro is a 5V microprocessor and the BME680 breakout board is a 3V device, the _SDA_ and _SCL_ pins need to be level-shifted in both directions and care has to be taken to choose a  logic level converter which is compatible with I2C as most are not.

## Function
The BME680s are instantiated and initialized in the setup() method with the following explicit values:
* Temperature and humidity sensors are turned on with 16x oversampling
* [IIR](https://en.wikipedia.org/wiki/Infinite_impulse_response) filtering is turned on to 16x
* Pressure and Air Quality sensors are turned off

After initialization the program loops infinitely. It displays the temperature in degrees Celsius, the humidity in % for both devices.  The program then pauses 10 seconds and repeats.
