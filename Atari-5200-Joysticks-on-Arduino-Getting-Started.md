This is considered an advanced setup because it requires the programming of two Arduinos and has a calibration step.

# What You Need
1. Two [Arduino Unos](http://www.amazon.com/Arduino-UNO-board-DIP-ATmega328P/dp/B006H06TVG)
2. Two [USB cables](http://www.amazon.com/AmazonBasics-Hi-Speed-A-Male-B-Male-Meters/dp/B001TH7GUA/) to connect the Arduino to your computer
3. [DB15 M/F cable](https://www.amazon.com/Your-Cable-Store-10-DB15/dp/B002HYJS7I)
4. [DB15 Male Breakout Board to Screw Terminals](https://www.amazon.com/gp/product/B07MQJ7PP9/)
5. [DB15 Male to 2 Female Splitter](http://www.l-com.com/d-sub-db15-y-splitter-adapter-db15m-db15f-db15f)
6. Wires connect to the breakout board, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. Firmware for the Arduino
3. PC software to connect to the Arduino and display the controller

#2 and #3 above are included in the release package of RetroSpy. The firmware is located in the `experimental\Atari5200` folder and is called `Atari5200.ino`. Just run RetroSpy.exe to launch the display software.

# Instructions

## Wiring

It is possible to solder jumper wires onto each wire of the extension cable like some other platforms, but since Atari 5200 joysticks use a standard DB15 port, we can build a cable with no soldering required.

## Hooking it up

1.  Take the DB15 cable, wires, DB15 Breakout Board, DB15 splitter and optional headers you have acquired and put them together in this configuration:

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/ataricable.jpg)

2. Hook up the breakout board to to the two Arduinos according to this pinout.

| DB15 Pin | Arduino 1 Pin | Arduino 2 Pin |
|:-------:|:-------------------:|:-------------------:|
|    1    |         Digital 2          | Not Connected |
|    2    |         Digital 3          | Not Connected |
|    3    |         Digital 4          | Not Connected |
|    4    |         Digital 5          | Not Connected |
|    5    |         Digital 8           | Not Connected |
|    6    |           Digital 9            | Not Connected |
|    7    |    Digital 10    | Not Connected |
|    8    |    Digital 11 | Not Connected |
|    9    |          Not Connected          | Not Connected |
|    10    |          Analog 0          | Not Connected |
|    11    |          Not Connected          | Analog 0 |
|    12    |          Not Connected          | Not Connected |
|    13    |          Digital 6           | Not Connected |
|    14    |          Digital 7           | Not Connected |
|    15    |          GND          | GND|
|         |  Digital 12 | Digital 12 |

3. Plug a USB cable into each Arduino.

4. Plug the other ends of the USB cables into the display PC.  Avoid pressing any buttons on the connected joystick once the Arduinos have power.

5. Power on your console.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cables to your Arduino and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Once installed, open the Arduino software, you should see "Arduino Uno on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.  Make sure COMX is your the Arduino wired up as your 1st Arduino.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/emptyide.png)

4. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

5. Select File->Open and open the ``Atari5200.ino`` file from the `experimental\Atari5200` folder of the unzipped RetroSpy release.

7. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Arduino. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Arduino again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

8. Now select your 2nd Arduino in the Arduino IDE the `Tools` -> `Port` menu.  Uncomment out `#define Y_AXIS` from `Atari5200.ino`.  Repeat Step 7. 

9. Run ``RetroSpy.exe``.

10. The selection here should be pretty straightforward, select the two 'COMX' ports that the Arduinos are on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.

11. If you didn't press any buttons on the joystick you should see the display of the joystick moving erratically.  This means the joystick is ready to be calibrated.  If you accidently pushed a joystick button to enter calibration reset press # and * at the same time on the conntected controller.  To calibrate simply move the joystick is full range of motion in every direction until the display settles down into what you expect it should look like.  Once everything looks good, push any one of the orage side buttons on the controller.  This calibration only needs to be done when you power up the Arduinos, it persists across console restarts.  If you ever need to recalibration simply press * and # at the same time.