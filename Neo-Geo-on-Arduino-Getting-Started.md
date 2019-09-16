# What You Need
1. [Arduino Uno](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)
2. [USB cable](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer
3. [Neo-Geo Controller extension cable](https://www.amazon.com/Tomee-Controller-Extension-not-machine-specific/dp/B07L6FC5R3)
2. [DB15 Male Breakout Board](https://www.amazon.com/DB15-Breakout-Connector-Pin-Male/dp/B073RGHNVD)
3. [DB15 Male to 2 Female Splitter](http://www.computercableinc.com/ccinc/products.jsp?sub=y+splitter+adapters&id=9953)
6. Wires connect to the breakout board, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. PC software to connect to the Arduino and display the controller

#2 and #3 above are included in the release package of RetroSpy. The firmware is located in the `firmware` folder and is called `firmware.ino`. Just run RetroSpy.exe to launch the display software.

# Instructions

## Wiring

It is possible to solder jumper wires onto each wire of the extension cable like some other platforms, but since Neo-Geo controllers use a standard DB15 port, we can build a cable with no soldering required.

## Hooking it up

1.  Take the Neo-Geo extension cable, wires, DB15 Breakout Board, DB15 Y cable and optional headers you have acquired and put them together in this configuration:

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/ataricable.jpg)

2. Hook up the breakout board to to your Arduino according to this pinout.

| DB15 Pin | Arduino Digital Pin |
|:--------:|:-------------------:|
|    1     |    Not Connected    |
|    2     |    Not Connected    |
|    3     |          2          |
|    4     |          3          |
|    5     |          4          |
|    6     |          5          |
|    7     |          6          |
|    8     |    Not Connected    |
|    9     |    Not Connected    |
|    10    |    Not Connected    |
|    11    |          7          |
|    12    |          8          |
|    13    |          9          |
|    14    |          10         |
|    15    |          11         |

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

6. Now uncomment the option for `MODE_NEOGEO`. Note that `MODE_SNES` is uncommented in this image. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/uncomment.png)

7. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

8. Run ``RetroSpy.exe``.

9. The selection here should be pretty straightforward, select the 'COMX' port that the Arduino is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
