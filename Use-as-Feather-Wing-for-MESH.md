The board can be used to connect Adafruit Feather line of microcontroller boards to Sony MESH GPIO tag.

![FeatherWing_MESH](img/withFeatherMESH2.JPG)

## SONY MESH GPIO pinout

SONY MESH GPIO tag has got 10 pins:

* Digital In x 3 pins
* Digital Out x 3 pins
* Analog In x 1 pin
* PWM Out x 1 pin
* Vo x 1 pin
* GND x 1 pin

![gpio_pins](img/gpio_pin1.jpg)
![gpio_pin_functions](img/gpio_pin2.jpg)

*) Pictures are copied from:
http://meshprj.com/support/faq/gpio/

## Connection diagram

| MESH | Feather | Note |
| --- | --- | --- |
| AIN | Not connected (default) or A0 | Feather's A0 is DAC capable. Need to modify JP2. |
| PWMOUT | A5 |  |
| DOUT1 | 13 | Connected to LED on Feather board |
| DOUT2 | 12 |  |
| DOUT3 | 11 |  |
| DIN1 | 10 |  |
| DIN2 | 6 |  |
| DIN3 | 5 |  |
| Vo | Not Connected (default) or 3v | short JP1 to connect Vo to 3v (Warning!!)|
| GND | GND |  |

## Adafruit Feather pinout

![Feather M0 basic pinout](https://cdn-learn.adafruit.com/assets/assets/000/046/244/original/adafruit_products_Feather_M0_Basic_Proto_v2.2-1.png?1504885373)

## Modify JP2 to connect AIN and A0

![JP2](img/JP2.png)

To connect MESH's AIN to Feahter's A0 pin, add a blob of solder onto a side of JP2.
And cut out the existing short connection.

## Supplying power from MESH to Feather (Experts only!)

If you want to supply power from MESH to Feather, add a blog of solder onto JP1.

![JP1](img/JP1.png)

Note that MESH's Vo pin can only supply upto 100mA!
WARNING!!! Do NOT power Feather by its USB port nor by its JST battery connector!
There is no reverse current protection thus current from Feather 3v pin may flow into MESH's Vo pin.


## Example Arduino sketch

[Example Arduino sketch](https://github.com/aerialist/FeatherWing-for-MESH/blob/master/featherwing-for-mesh/featherwing-for-mesh.ino) is in feather-for-mesh folder.
