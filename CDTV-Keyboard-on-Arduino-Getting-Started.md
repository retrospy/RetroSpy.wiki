# What You Need

1. [Arduino Uno](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)  You might be able to find this cheaper elsewhere.  A clone such as [Funduino](https://www.foxytronics.com/products/265-funduino-uno-r3) works just as well.
2. [USB cable](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer
3. [5-Pin Midi Cable](https://www.amazon.com/Hosa-MID-305BK-5-Pin-MIDI-Cable/dp/B000068NTU)
4. Two 5-Pin Mini DIN to Standard MIDI DIN Adapter Cable like [these](https://www.ebay.com/itm/Creative-E-mu-Compatable-5-Pin-Mini-DIN-to-Standard-MIDI-DIN-Adapter-Cable/162313237888?hash=item25ca9f7580:g:T1MAAOSwA3dYSYFh)
5. [5-Pin Mini-DIN Pass-through Breakout Board](https://elabbay.myshopify.com/collections/camera/products/mdin5-f-f-v1a-mini-din-5-female-to-female-pass-through-adapter-breakout-board)
6. Wires connect to the breakout board, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. PC software to connect to the Arduino and display the controller

\#2 and #3 are included in the release package of RetroSpy.  The firmware is located in the ``experimental/AmigaKeyboard`` folder and is called ``AmigaKeyboard.ino``.   Just run ``RetroSpy.exe`` to launch the display software.

# Instructions

## Wiring

It is possible to solder jumper wires onto each wire of the extension cable like some other platforms, but since the Amiga keyboard uses a standard mini-DIN port, we can build a cable with no soldering required.

1.  Connect the kebyoard to one end of the breakout board and the 6-Pin Mini-DIN Serial cable to both the CD32 and the other end of the breakout board.
2.  Connect CDTV keyboard pin 2 to Arduino pin 4, CD32 keyboard pin 3 to Arduino pin 3 and CDTV keyboard pin 1 to Arduino GND.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Arduino and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Once installed, open the Arduino software, you should see "Arduino Uno on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/emptyide.png)

6. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

7. Select File->Open and open the ``AmigaKeyboard.ino`` file from the ``experimental/AmigaKeyboard`` folder of the unzipped RetroSpy release.

8. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

9. Run ``RetroSpy.exe``.

10. The selection here should be pretty straightforward, select the 'COMX' port that the Arduino is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
