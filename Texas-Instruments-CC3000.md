#Texas Insturments CC3000 is a Wi-Fi (2.4GHz) module that communicates over SPI to a host microcontroller.



##Break-out Boards
* [Adafruit CC3000](http://www.adafruit.com/products/1469)
* [Evaluation Module](http://www.ti.com/tool/cc3000em CC3000)

##Documentation
* [CC3000 Wiki](http://processors.wiki.ti.com/index.php/CC3000)
* [CC3000 API] (http://software-dl.ti.com/ecs/simplelink/cc3000/public/doxygen_API/v1.11.1/html/index.html)

##Libraries
* [Host Driver Version 1.11.1](http://www.ti.com/litv/zip/swrc263C)


***


##Wiring
Pins on the CC3000:              Pins on the Microcontroller:
* IRQ  (Interrupt Request)  ->     Any pin with INT# (i.e. INT0, INT1, INT2, ...).
* VBEN (Enable)             ->     Any standard GPIO.
* CS   (Chip Select)        ->     Connect to Slave Select (SS).
* MOSI (SPI LINE)           ->     Connect to MOSI.
* MISO (SPI LINE)           ->     Connect to MISO.
* CLK (SPI Clock)           ->     Connect to SCLK.
* VIN (5V Input)            ->     Connect to Vcc.
* 3V3 (3.3V Output)         ->     You can leave this disconnected.
* GND (Ground)              ->     Connect to ground.