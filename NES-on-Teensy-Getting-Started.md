# What You Need
1. [Teensy 3.5 with Pins](https://www.amazon.com/PJRC-Teensy-3-5-with-pins/dp/B072MZW2KZ/ref=sr_1_cc_1?s=aps&ie=UTF8&qid=1550771504&sr=1-1-catcorr&keywords=teensy+3.5+pins)
2. [USB cable](https://www.amazon.com/Staging-Product-Not-Retail-Sale/dp/B0741WGQ36/ref=sr_1_1_sspa?s=electronics&ie=UTF8&qid=1548799929&sr=1-1-spons&keywords=micro+USB+cable&psc=1) to connect the Teensy to your computer
3. [NES controller extension cable](https://www.amazon.com/Wiresmith-Extension-Original-Nintendo-NES-Controller/dp/B07T536CSB)
4. (Optional) [Breadboard](https://www.amazon.com/EL-CP-003-Breadboard-Solderless-Distribution-Connecting/dp/B01EV6LJ7G/ref=pd_lpo_vtph_21_bs_img_1?_encoding=UTF8&psc=1&refRID=NW19FZVRQYZDFQC900X00)
5. Wires to solder into the controller extension cable to go to the Arduino, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78)
6. Wire cutters/strippers
7. Soldering iron and solder
8. Electrical tape and/or heat shrink tubing
9. Digital multimeter or a cheap continuity tester 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. [The latest Teensyduino software](https://www.pjrc.com/teensy/td_download.html)
3. Firmware for the Teensy
4. PC software to connect to the Teensy and display the controller

#3 and #4 above are included in the release package of RetroSpy. The firmware is located in the `firmware-teensy` folder and is called `firmware-teensy.ino`. Just run RetroSpy.exe to launch the display software.

# Instructions

## Wiring

This is the most time consuming piece, especially if you have never done any wiring/soldering before.  NOTE: The images in this tutorial are for a N64, but the principle is the same for the NES.

1. First you will need to cut your controller extension cable so you can splice into the wires (consider which spot in the extension cable to cut, game system side, controller side, middle)

![](https://raw.githubusercontent.com/jaburns/NintendoSpy/master/docs/tutorial-images/cut.jpg)

2. Use your exacto knife or box cutters to very carefully cut away and peel back the plastic covering on both halves, about 2-3 inches should be good enough.

3. Use wire strippers to strip back about 1/2 an inch of the plastic covering on each wire. In my case I had to carefully use my exacto knife because the wires were too small for the stripper, I rotated the wire against the blade until I could pull the plastic off the end.

![](https://raw.githubusercontent.com/jaburns/NintendoSpy/master/docs/tutorial-images/stripped.jpg) 

4. Next you will need to use a digital multimeter or continuity tester to figure out which pin on your controller plugin goes to which wire in the extension cable, make sure to write down your findings.  Do NOT trust the color of the wires, the colors will vary from cable to cable.

5. For the NES you need to splice the Latch(OUT 0), Data(D1), and Clock(CUP) lines based on this pinout.  If you want support for the Power Pad you also need to splice D3 and D4.

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/nes-pinout.png) 

6. Figure out the length you need between your controller extension cable/Arduino and cut and strip a wire for each wire you are going to splice into.

7. Solder each wire back together with your spliced wires, here's what mine looked like when finished I soldered them this way (instead of end-to-end) because this will provide more strain relief against the small controller extension wires possibly breaking with use.

![](http://i.imgur.com/heGzrDe.jpg) 

8. After soldering everything back together, test out your extension cable with your game system to see that it still works before proceeding.

9. Use electrical tape to tape up each wire separately.

![](http://i.imgur.com/dOF7cG4.jpg)

10. Again use electrical tape to tape all the wires back together, make sure to tape all the way back up to where the extension cable covering starts

![](http://i.imgur.com/U3MjsdA.jpg).

## Hooking it up

1. Hook up the newly spliced extension cable to your Arduino according to this pinout.  Some controller extension cables will not have wires for Zp.LS and Zp.TP.  This is fine for spying on controllers, but you will not be able to use the cable to spy on the PowerPad.

|   NES   | Teensy Digital Pin |
|:-------:|:-------------------:|
|   GND   |    GND    |
|  Clock  |         21          |
|  Latch  |          8          |
|   Data  |          6          |
|   5V    |    Not Connected    |
|  Zp.LS  |    7    |
|  Zp.TP  |    20    |

2. Plug the controller into the controller extension cable.

3. Plug the controller extension cable into the NES.

4. Plug the USB cable into the Teensy.

5. Plug the other end of the USB cable into the display PC.

6. Power on your console.

## Software and Setup

Once the wiring is done and everything is hooked up to your game system and computer, now for the easy part.

1. Plug in the USB cable to your Arduino and PC.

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

7. Select File->Open and open the ``firmware-teensy.ino`` file from the firmware folder of the unzipped RetroSpy release.

8. Now uncomment the option for `MODE_NES`. Note that `MODE_SNES` is uncommented in this image. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/uncomment.png)

9. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Teensy. You will very likely need to push the button on the board in order to program it.  It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Teensy again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

10. Run ``RetroSpy.exe``.

11. The selection here should be pretty straightforward, select the 'COMX' port that the Teensy is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
