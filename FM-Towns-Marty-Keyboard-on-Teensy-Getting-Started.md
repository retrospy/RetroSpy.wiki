This guide is for connecting an FM Towns Marty keyboard, but the same firmware can be used to also support the mouse.  While this guide only covers connecting a keyboard, but the same board can support a mouse at the same time as a keyboard.

# What You Need
1. [Teensy 3.5 with Pins](https://www.amazon.com/PJRC-Teensy-3-5-with-pins/dp/B072MZW2KZ/ref=sr_1_cc_1?s=aps&ie=UTF8&qid=1550771504&sr=1-1-catcorr&keywords=teensy+3.5+pins)
2. [USB cable](https://www.amazon.com/Staging-Product-Not-Retail-Sale/dp/B0741WGQ36/ref=sr_1_1_sspa?s=electronics&ie=UTF8&qid=1548799929&sr=1-1-spons&keywords=micro+USB+cable&psc=1) to connect the Teensy to your computer
3. Wires to solder into the controller cable to go to the Arduino, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78)
4. Wire cutters/strippers
5. Soldering iron and solder
6. Electrical tape and/or heat shrink tubing
7. Digital multimeter or a cheap continuity tester 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. [The latest Teensyduino software](https://www.pjrc.com/teensy/td_download.html)
3. Firmware for the Teensy
4. PC software to connect to the Teensy and display the controller

#3 and #4 above are included in the release package of RetroSpy. The firmware is located in the `experimental\FMTownsMarty` folder and is called `FMTownsMarty.ino`. Just run RetroSpy.exe to launch the display software.

# Instructions

## Wiring

This is the most time consuming piece, especially if you have never done any wiring/soldering before.  NOTE: The images in this tutorial are for a N64, but the principle is the same for the FM Towns Marty.  Unfortunately FM Towns Marty keyboard extension cables appear to not actually exist, so you will have to cut into the actual controller cable.  This is non-ideal, but unless I can source the keyboard port to build extension cables there really isn't another option.

1. First you will need to cut your controller cable so you can splice into the wires (consider which spot in the extension cable to cut, game system side, controller side, middle)

![](https://raw.githubusercontent.com/jaburns/NintendoSpy/master/docs/tutorial-images/cut.jpg)

2. Use your exacto knife or box cutters to very carefully cut away and peel back the plastic covering on both halves, about 2-3 inches should be good enough.

3. Use wire strippers to strip back about 1/2 an inch of the plastic covering on each wire. In my case I had to carefully use my exacto knife because the wires were too small for the stripper, I rotated the wire against the blade until I could pull the plastic off the end.

![](https://raw.githubusercontent.com/jaburns/NintendoSpy/master/docs/tutorial-images/stripped.jpg) 

4. Next you will need to use a digital multimeter or continuity tester to figure out which pin on your controller plugin goes to which wire in the extension cable, make sure to write down your findings.  Do NOT trust the color of the wires, the colors will vary from cable to cable.

5. For the FM Towns Marty keyboard you need to splice the Data (pin ?) and GND (pin ?) lines based on this pinout.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/marty_keyboard.jpg) 

6. Figure out the length you need between your controller cable/Teensy and cut and strip a wire for each wire you are going to splice into.

7. Solder each wire back together with your spliced wires, here's what mine looked like when finished I soldered them this way (instead of end-to-end) because this will provide more strain relief against the small controller extension wires possibly breaking with use.

![](http://i.imgur.com/heGzrDe.jpg) 

8. After soldering everything back together, test out your extension cable with your game system to see that it still works before proceeding.

9. Use electrical tape to tape up each wire separately.

![](http://i.imgur.com/dOF7cG4.jpg)

10. Again use electrical tape to tape all the wires back together, make sure to tape all the way back up to where the extension cable covering starts

![](http://i.imgur.com/U3MjsdA.jpg).

## Hooking it up

1. Hook up the newly spliced extension cable to your Teensy according to this pinout.

|   Marty Keyboard Port | Teensy Pin |
|:-------:|:-------------------:|
|  1      |   Not Connected |
|  2  |          Not Connected          |
|  3 |          Not Connected          |
|  4  |          Not Connected          |
|  5  |    Not Connected |
|  6  |    Not Connected    |
|  7  | Not Connected |
|  8  | Not Connected |

2. Plug the controller into the console.

4. Plug the USB cable into the Teensy.

5. Plug the other end of the USB cable into the display PC.

6. Power on your console.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Teensy and PC.

2. Install the [latest Arduino software](http://arduino.cc/en/Main/Software), download the Windows Installer option.

3. Install the [latest Teensyduino software](https://www.pjrc.com/teensy/td_download.html), download the Windows Installer option.

4. Once installed, open the Arduino software, go to the Tools menu and set:

|   Option      |       Value         |
|:-------------:|:-------------------:|
|   Board       |   Teensy 3.5        |
|  USB Type     |    Serial           |
| CPU Speed     |    168 MHz (overclock)   |
|  Optimize     |    Fastest + pure-code with LTO    |

5. You should now see "Teensy 3.5, Serial, 168 MHz (overclock), Fastest + pure-code with LTO, US English on COMX" at the bottom right corner if everything is working. If not, you may need to restart and/or replug the USB connector.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/TeensyOnCom7.png)

6. Download and unzip the [latest release of RetroSpy](https://github.com/zoggins/RetroSpy/releases/latest) somewhere.

7. Select File->Open and open the ``FMTownsMarty.ino`` file from the `experimental\FMTownsMarty` folder of the unzipped RetroSpy release.

8. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Teensy. It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Teensy again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

9. Run ``RetroSpy.exe``.

10. The selection here should be pretty straightforward, select the 'COMX' port that the Teensy is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
