# Instructions for building your own Roxie display
## Order the PCB on JLCPCB

1. Go to [JLCPCB](https://jlcpcb.com/) and click on "QUOTE NOW".

![JLCPCB](https://github.com/charclo/roxie-hardware/blob/master/img/JLCPCB.png)

2. Click "Add your gerber file" and upload the roxie.zip file from the gerber folder of this repository. You should now see the PCB board front and back being loaded.

![Gerbers](https://github.com/charclo/roxie-hardware/blob/master/img/gerber.png)

3. All standard options are fine. Just select the required quantity (min is 5), save to the cart and finish ordering. I received my board in less then 2 weeks.

## Order an Arduino Nano Every
Order an [Arduino Nano Every](https://store.arduino.cc/arduino-nano-every) from your local electronics shop or on the internet. This Arduino can be programmed with a micro-USB cable.
## Order the TFT screen
The screen you need to order is a 2.0 inch TFT with a resolution of 176 * 220 pixels and a ILI9225 driver, you can order it on Aliexpress, for example [here](https://www.aliexpress.com/item/32955160411.html?spm=a2g0o.productlist.0.0.7fa17c7bTxUMTz&algo_pvid=6845c77f-da87-40de-ab07-8c91b6ea975f&algo_expid=6845c77f-da87-40de-ab07-8c91b6ea975f-1&btsid=0b0a556016058821061057975e2ed1&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_).
## Soldering
Solder the Arduino and the screen to the board. It should look like this:

![](https://github.com/charclo/roxie-hardware/blob/master/img/roxie2.jpeg)

## Programming the arduino
Insctructions for programming the Arduino can be found [here](https://github.com/charclo/roxie-firmware/wiki).
## Connect Roxie display
Connect the Roxie display to a VESC compatible controller. If the connections are correct the screen will show the telemetrics from the VESC like this:

![](https://github.com/charclo/roxie-firmware/blob/master/img/roxie.jpeg)
