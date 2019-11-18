# What You Need

It is possible to operate both wired and wireless spying at the same time, but its not required.  You can do either wired or wireless if you choose.

## Components needed for both wireless and wired controllers

1. [Arduino Uno](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)  You might be able to find this cheaper elsewhere.  A clone such as [Funduino](https://www.foxytronics.com/products/265-funduino-uno-r3) works just as well.
2. [USB cable](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer

## Components and Equipment needed wireless controllers

1. An IR Receiver tuned to 38kHz, I used a [TSOP38238](https://www.adafruit.com/product/157)
2. Wires to connect the IR receiver to the Ardiuno, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Components and Equipment needed for wired controllers

1. [8-Pin Mini-DIN Serial Cable](https://www.amazon.com/C2G-02318-Mini-DIN-Serial-Meters/dp/B0002GWN84)
2. [8-Pin Mini-DIN Pass-through Breakout Board](https://elabbay.myshopify.com/collections/camera/products/mdin8-f-f-v2a-mini-din-8-female-to-female-pass-through-adapter-breakout-board-elabguy)
3. Wires connect to the breakout board, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. cyborg5's IRLib2 Ardunio library, found [here](https://github.com/cyborg5/IRLib2)
4. PC software to connect to the Arduino and display the controller

\#2 and #4 are included in the release package of RetroSpy.  The firmware is located in the ``experimental/cdi`` folder and is called ``cdi.ino``.   Just run ``RetroSpy.exe`` to launch the display software.

# Instructions

## Wiring

It is possible to solder jumper wires onto each wire of the extension cable like some other platforms, but since teh CD-i uses a standard mini-DIN port, we can build a cable with no soldering required.

### Wireless

1. Connect the data pin of the IR Receiver to Arduino Pin 2.  The IR receiver will also likely need 5V and GND, so connect accordingly.

### Wired

1.  Connect the controller to one end of the breakout board and the 8-Pin Mini-DIN Serial cable to both the CD-i and the other end of the breakout board.
2.  Connect CD-i controller Pin 2 to Arduino Pin 9 and Pin 5 to Arduino GND.  **NOTE**: The breakout board I linked above has Pin 2 marked as Pin 9 and Pin 5 was marked as Pin 2, if you are using the same breakout board connect Pin 9 and Pin 2 of the breakout board to Pin 9 and GND of the Arduino.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Arduino and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Once installed, open the Arduino software, you should see "Arduino Uno on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/emptyide.png)

4. Install cyborg5's IRLib2 library.  Installation directions are [here](https://github.com/cyborg5/IRLib2).

5. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

6. Select File->Open and open the ``cdi.ino`` file from the ``experimental/cdi`` folder of the unzipped RetroSpy release.

7. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

8. Run ``RetroSpy.exe``.

9. The selection here should be pretty straightforward, select the 'COMX' port that the Arduino is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
