The board can be used as a GPIO accessory for Sony MESH GPIO tag, featuring three buttons for Digital In, three LED's for Digital Out, a potentiometer for Analog In and another LED for PWM Out.

![accessory](img/withMESHGPIOTAG_top.JPG)

## DIN

There are three buttons connected to three DIN's: DIN1, DIN2 and DIN3.
They are normally pull-up (i.e. HIGH) and becomes LOW when pressed.

In order to get trigger by pressing a button, drag&drop GPIO tag block on MESH app, choose "Digital in", select one of DIN pin and set trigger to "High -> Low".

![din](img/din_high2low.PNG)

You could set trigger to "Low -> High" to detect release of a button.

## DOUT

Three LED's are connected to three DOUT's: DOUT1, DOUT2 and DOUT3.

To turn on LED, drag&drop GPIO tag block on MESH app, choose "Digital out", select one of DOUT pin and set value to "High"

![dout_high](img/dout_high.PNG)

To turn it off, drag&drop another GPIO tag block and set value to "Low"

![dout_low](img/dout_low.PNG)

## PWM Out

A LED is connected to PWM Out pin and you can control the brightness by changing the Duty Ratio. The higher the duty ratio, the blighter the LED would light.

![pwmout](img/pwmout.PNG)

## Analog In

A potentiometer (= volume) is connected to Analog In and you can make trigger by turning the potentiometer.
There is a companion LED to give visual clue what value to expect.

Note that this circuit requires a power source (i.e. Vout to be HIGH)

![JP2](img/JP2.png)

To use Analog In trigger, you need to turn on Vout first.

![vo](img/vo_on.PNG)

Then you can place another GPIO tag block, choose "Analog In" then select trigger and adjust Threshold(V).

![ain](img/ain.PNG)

Unfortunately live value preview doesn't seem to exist for GPIO tag block although it exist for other analog sensor blocks...
