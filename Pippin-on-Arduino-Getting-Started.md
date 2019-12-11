# What You Need
1. [Arduino Uno](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)
2. [USB cable](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer
3. Wires to solder into the controller extension cable to go to the Arduino, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78)
4. Wire cutters/strippers
5. Soldering iron and solder
6. Electrical tape and/or heat shrink tubing
7. Digital multimeter or a cheap continuity tester 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. PC software to connect to the Arduino and display the controller

#2 and #3 above are included in the release package of RetroSpy. The firmware is located in the `experimental\pippin` folder and is called `pippin.ino`. Just run RetroSpy.exe to launch the display software.

# Instructions

## Wiring

This is the most time consuming piece, especially if you have never done any wiring/soldering before.  NOTE: The images in this tutorial are for a N64, but the principle is the same for the Pippin.  Unfortunately PC-FX extension cables or P-ADB to ADB adapters are incredibly rare.  One option is to harvest an s-video extension cable and the extension port of a broken Game Gear to build adapters so that you could use a 4 pin Mini-Din breakout board, the only other option is to cut into the actual controller cable.  This is non-ideal, but if building your own P-ADB to ADB converters is not possible there really isn't another option.

1. First you will need to cut your controller cable so you can splice into the wires (consider which spot in the extension cable to cut, game system side, controller side, middle)

![](https://raw.githubusercontent.com/jaburns/NintendoSpy/master/docs/tutorial-images/cut.jpg)

2. Use your exacto knife or box cutters to very carefully cut away and peel back the plastic covering on both halves, about 2-3 inches should be good enough.

3. Use wire strippers to strip back about 1/2 an inch of the plastic covering on each wire. In my case I had to carefully use my exacto knife because the wires were too small for the stripper, I rotated the wire against the blade until I could pull the plastic off the end.

![](https://raw.githubusercontent.com/jaburns/NintendoSpy/master/docs/tutorial-images/stripped.jpg) 

4. Next you will need to use a digital multimeter or continuity tester to figure out which pin on your controller plugin goes to which wire in the extension cable, make sure to write down your findings.  Do NOT trust the color of the wires, the colors will vary from cable to cable.

5. For the Pippin you need to splice the ADB Data (pin 1), GND (pin 4) based on this pinout.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/pippinadapter_01.jpg)

6. Figure out the length you need between your controller extension cable/Arduino and cut and strip a wire for each wire you are going to splice into.

7. Solder each wire back together with your spliced wires, here's what mine looked like when finished I soldered them this way (instead of end-to-end) because this will provide more strain relief against the small controller extension wires possibly breaking with use.

![](http://i.imgur.com/heGzrDe.jpg) 

8. After soldering everything back together, test out your extension cable with your game system to see that it still works before proceeding.

9. Use electrical tape to tape up each wire separately.

![](http://i.imgur.com/dOF7cG4.jpg)

10. Again use electrical tape to tape all the wires back together, make sure to tape all the way back up to where the extension cable covering starts

![](http://i.imgur.com/U3MjsdA.jpg).

## Hooking it up

1. Hook up the newly spliced extension cable to your Arduino according to this pinout. Most likely your cable will only contain 4 wires as there is no documented use for pins 5 through 10.

|   Pippin | Arduino Digital Pin |
|:-------:|:-------------------:|
|   1 (ADB Data)     |   2 |
|  2 |          Not Connected         |
|  3|          Not Connected          |
|   4 (GND)|          GND          |
|  5|          Not Connected          |
|  6|          Not Connected          |
|  7|          Not Connected          |
|  8|          Not Connected          |
|  9|          Not Connected          |
|  10|          Not Connected          |

2. Plug the controller into the controller extension cable.

3. Plug the controller extension cable into the Pippin.

4. Plug the USB cable into the Arduino.

5. Plug the other end of the USB cable into the display PC.

6. Power on your console.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Arduino and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Once installed, open the Arduino software, you should see "Arduino Uno on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/emptyide.png)

4. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

5. Select File->Open and open the ``pippin.ino`` file from the `experimental\pippin` folder of the unzipped RetroSpy release.

6. Now uncomment `#define CURRENT_SPY_ADDRESS 0xF` to spy on a controller in port 1 or `#define CURRENT_SPY_ADDRESS 0xE` to spy on a controller in port 2.  Due to the bus nature of the ADB, it is possible to spy on a controller that isn't spliced from another hooked up controller that is spliced.  Someday I might make it so you can display both controllers at the same time, but seeing as the Pippin is the worst console of all time I doubt the demand for this feature is high.

7. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

8. Run ``RetroSpy.exe``.

9. The selection here should be pretty straightforward, select the 'COMX' port that the Arduino is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
