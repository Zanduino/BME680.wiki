*Arduino* sketch for an ESP32 microprocessor to read measurements from a Bosch BME680 sensor using SPI and to optionally log that data to a SD card, if attached.  The data is served on a web page on the ESP32 and clients can view the real-time data from the BME680 using a browser on the same Wi-Fi network as the ESP32 is connected to. This example was added at Version v1.0.7 of the library.

## Compatibility
The sketch was written for the ESP32 microprocessor and was designed and tested on a [ESP32 Huzzah Feather](https://www.adafruit.com/product/3405).  The program will not compile or run on non-ESP based systems.
The following changes will need to be done to the example program in order to run:
| Variable           | Change   |
| ------------------ | ------- |
| WIFI_SSID          | Change this value from "NetworkSSID" to your Wi-Fi network name |
| WIFI_PASSWORD      | Change this value from "Password" to the password of your selected Wi-Fi network |
| SD_CARD_SPI_CS_PIN | The example was written using Pin 21 (general GPIO) on the ESP32 for SPI chip select |
| SD_CARD_SPI_CD_PIN | The example uses Pin A5 (general GPIO) on the ESP32 for carrier detect to see if a SD-Card is inserted |

<img src="https://github.com/SV-Zanshin/BME680/blob/master/Images/Feather_SD_BME680.jpg" align="center" width="100%"/> 

Breadboard example above using an [ESP32 Huzzah Feather](https://www.adafruit.com/product/3405), a [Sparkfun BME680 Breakout board](https://www.sparkfun.com/products/16466) and a [Sparkfun SD-Card breakout board](https://www.sparkfun.com/products/544). Since the ESP32 is a 3V system there is no level-shifting required for either th BME680 or the SD-Card breakout.

The wires I used are color-coded as follows:

| Color  | Name | Description |
| ------ | ---- | ----------- |
| White  | CD   | Carrier-detect pin pulled low when a SD-Card is inserted into the slot|
| Yellow | SCK  | SPI System Clock pin |
| Orange | MOSI | "Master Out, Slave In" SPI pin |
| Green  | MISO | "Master In, Slave Out" SPI pin |
| Blue   | CS   | Chip-Select for SD-Card |

## Description
This demo program will log readings the SD-Card (if attached) every second. The web page being served will refresh every 10 seconds on the client side and trigger updating the data to be displayed.

## Function
The BME680 is initialized in the setup() method with the following explicit values:
* Gas measurement is turned off
* 16x oversampling for Temperature, Humidity and Pressure
* [IIR](https://en.wikipedia.org/wiki/Infinite_impulse_response) filtering is turned on to 4x

If the "CD" pin is high it means that either no SD-Card has been inserted or there is no SD-Breakout board attached and subsequently the data logging to SD-Card is turned off. If the pin has been pulled low, then the SD-Breakout is initialized and data is appended to the file "BME680.CSV". The SD-Card buffer is not flushed every time, but only every SD_FLUSH_INTERVAL seconds in order to reduce energy consumption.

Then the Wi-Fi system is initialized using the user values for WIFI_SSID and WIFI_PASSWORD and the appropriate ISRs are set up for wireless to get triggered when the web page is to be served to a browser. The program will not continue if no wireless network connection can be established.

After initialization the program loops, infinitely. When a browser client opens a connect the ISR "handleRoot()" is called which loads the webpage. This contains an automated refresh every 10 seconds, which triggers a call to "handleADC()" that sends the new data to the client browser