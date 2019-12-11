# What You Need

1. [Arduino Uno](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)  You might be able to find this cheaper elsewhere.  A clone such as [Funduino](https://www.foxytronics.com/products/265-funduino-uno-r3) works just as well.
2. [USB cable](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer
3. An IR Receiver tuned to 40kHz, I used a [TSOP38240](https://www.adafruit.com/product/157)
4. Wires to connect the IR receiver to the Ardiuno, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. My fork of IRremote that supports the CDTV, found [here](https://github.com/zoggins/Arduino-IRremote/releases/latest)
4. PC software to connect to the Arduino and display the controller

\#2 and #4 are included in the release package of RetroSpy.  The firmware is located in the ``experimental/cdtv-remote`` folder and is called ``cdtv-remote.ino``.   Just run ``RetroSpy.exe`` to launch the display software.

# Instructions

1. Connect the data pin of the IR Receiver to Arduino Pin 2.  The IR receiver will also likely need 5V and GND, so connect accordingly.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Arduino and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Once installed, open the Arduino software, you should see "Arduino Uno on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/emptyide.png)

4. Install my IRremote library.  Just extract the contents of the zip file into `Documents\Arduino\libraries`

5. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

6. Select File->Open and open the ``cdi.ino`` file from the ``experimental/cdi`` folder of the unzipped RetroSpy release.

7. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

8. Run ``RetroSpy.exe``.

9. The selection here should be pretty straightforward, select the 'COMX' port that the Arduino is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
