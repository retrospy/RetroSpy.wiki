# Known Issues
1. The PS/2 implementation is very simple.  It doesn't correctly handle data coming back from the computer, so your mileage may vary if you try to use it for anything other than the Lyra 3 adapter on the CD32.
# What You Need
1. [Arduino Uno](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)
2. [USB cable](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer
3. [6 pin Mini-Din Male/Male Serial Cable](https://www.amazon.com/Mini-Din-Male-Black-Cable-feet/dp/B005J1LEZK)
4. [Mini Din 6 Female to Female pass-through adapter breakout board](https://elabbay.myshopify.com/products/mdin6-f-f-v2a-mini-din-6-female-to-female-pass-through-adapter-breakout-board-ps-2?_pos=13&_sid=150fc98e2&_ss=r)
5. Wires connect to the breakout board, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. PC software to connect to the Arduino and display the controller

#2 and #3 above are included in the release package of RetroSpy. The firmware is located in the `experimental\ps2keyboard` folder and is called `ps2keyboard.ino`. Just run RetroSpy.exe to launch the display software.

# Instructions

## Wiring

It is possible to solder jumper wires onto each wire of the extension cable like some other platforms, but since PS/2 uses a standard mini-din port, we can build a cable with no soldering required.

## Hooking it up

1.  Connect the controller to one end of the breakout board and the 8-Pin Mini-DIN Serial cable to both the CD-i and the other end of the breakout board.

2. Hook up the breakout board to to your Arduino according to this pinout. **NOTE**: The breakout board I used had the pins labeled wrong.  The pin pairs were switched.  1 & 2, 3 & 4 and 5 & 6 were all swapped, so you may need to verify which pin is which.

| PS/2 Pin | Arduino Digital Pin |
|:-------:|:-------------------:|
|    1    |          4          |
|    2    |          Not Connected          |
|    3    |          GND          |
|    4    |          Not Connected          |
|    5    |          3          |
|    6    |          Not Connected          |

3. Plug the USB cable into the Arduino.

4. Plug the other end of the USB cable into the display PC.

5. Power on your console.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Arduino and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Once installed, open the Arduino software, you should see "Arduino Uno on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/emptyide.png)

4. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

5. Select File->Open and open the ``firmware.ino`` file from the firmware folder of the unzipped RetroSpy release.

6. Now uncomment any special handling modes needed.

| Mode | Purpose |
|:-------:|:-------------------:|
|    `MODE_LYRA3`    |         For use with the Lyra 3 keyboard adapter for the Amiga CD32.          |

7. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

8. Run ``RetroSpy.exe``.

9. The selection here should be pretty straightforward, select the 'COMX' port that the Arduino is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
