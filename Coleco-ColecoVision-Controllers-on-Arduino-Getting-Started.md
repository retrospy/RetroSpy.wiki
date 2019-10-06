# Known Issues
- Up/Down/Left/Right do not display correctly when in the CollectorVision Phoenix menu.
- Common ground between the Arduino and the ColecoVision is required, but this poses some difficulty because the controller port does not have a common ground pin.  Below are some options to handle this.
    * You might get lucky and the power of AC will just magically make it work.  This is less likely to be the case if you are using a laptop as your display machine.  Running the Arduino through a powered USB hub might fix the problem on a laptop.
    * If you are using a CollectorVision Phoenix you can connect Arduino GND to the GND pin of either the PS/2 keyboard port or the SNES controller port.
    * If you don't need the second controller port you can connect pin 8 pin of the second controller port to Arudino GND.
    * If you don't need the spinner you can connect move pin 9 from Arduino digital pin 8 to Arduino GND, however you will lose the ability to display the spinner.
    * I am not sure if an actual ColecoVision ground its controller port shield, but if it does you could run the shield GND from your breakout plug to Arduino GND.

# What You Need
1. [Arduino Uno](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)
2. [USB cable](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer
3. [Atari/Genesis Controller extension cable](https://www.amazon.com/Retro-Bit-Sega-Genesis-Controller-Extension-Cable/dp/B0089ZLXHW)
4. [DB9 Male Breakout Board to Screw Terminals](https://www.amazon.com/gp/product/B00CLTP2O2/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)
5. [DB9 Male to 2 Female Splitter](https://www.amazon.com/gp/product/B007F2E188/ref=oh_aui_detailpage_o08_s00?ie=UTF8&psc=1)
6. Wires connect to the breakout board, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. Nico's PinChangeInterrupt Ardunio library, found [here](https://github.com/NicoHood/PinChangeInterrupt)
4. PC software to connect to the Arduino and display the controller

#2 and #4 are included in the release package of RetroSpy.  The firmware is located in the ``experimental/ColecoVision`` folder and is called ``ColecoVision.ino``.   Just run ``RetroSpy.exe`` to launch the display software.

# Instructions

## Wiring

It is possible to solder jumper wires onto each wire of the extension cable like some other platforms, but since ColecoVision joysticks use a standard DB9 port, we can build a cable with no soldering required.

## Hooking it up

1.  Take the Atari extension cable, wires, DB9 Breakout Board, DB9 Y cable and optional headers you have acquired and put them together in this configuration:

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/ataricable.jpg)

2. Hook up the breakout board to to your Arduino according to this pinout.

| DB9 Pin | Arduino Digital Pin |
|:-------:|:-------------------:|
|    1    |          2          |
|    2    |          3          |
|    3    |          4          |
|    4    |          5          |
|    5    |          9          |
|    6    |          6          |
|    7    |          7    |
|    8    |         10    |
|    9    |          8          |

3. Plug the USB cable into the Arduino.

4. Plug the other end of the USB cable into the display PC.

5. Power on your console.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Arduino and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Once installed, open the Arduino software, you should see "Arduino Uno on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/emptyide.png)

4. Install Nico's PinChangeInterrupt library.  Installation directions are [here](https://github.com/NicoHood/PinChangeInterrupt#installation).

5. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

6. Select File->Open and open the ``ColecoVision.ino`` file from the ``experimental/ColecoVision`` folder of the unzipped RetroSpy release.

7. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

8. Run ``RetroSpy.exe``.

9. The selection here should be pretty straightforward, select the 'COMX' port that the Arduino is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
