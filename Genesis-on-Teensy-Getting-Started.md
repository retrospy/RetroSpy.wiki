Both 3 and 6 button controllers are supported, as well as the Mega Mouse.

# What You Need
1. [Teensy 3.5 with Pins](https://www.amazon.com/PJRC-Teensy-3-5-with-pins/dp/B072MZW2KZ/ref=sr_1_cc_1?s=aps&ie=UTF8&qid=1550771504&sr=1-1-catcorr&keywords=teensy+3.5+pins)
2. [USB cable](https://www.amazon.com/Staging-Product-Not-Retail-Sale/dp/B0741WGQ36/ref=sr_1_1_sspa?s=electronics&ie=UTF8&qid=1548799929&sr=1-1-spons&keywords=micro+USB+cable&psc=1) to connect the Teensy to your computer
3. (Optional) [Breadboard](https://www.amazon.com/EL-CP-003-Breadboard-Solderless-Distribution-Connecting/dp/B01EV6LJ7G/ref=pd_lpo_vtph_21_bs_img_1?_encoding=UTF8&psc=1&refRID=NW19FZVRQYZDFQC900X00)
4. [Atari/Genesis Controller extension cable](https://www.amazon.com/Retro-Bit-Sega-Genesis-Controller-Extension-Cable/dp/B0089ZLXHW)
5. [DB9 Male Breakout Board to Screw Terminals](https://www.amazon.com/gp/product/B00CLTP2O2/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)
6. [DB9 Male to 2 Female Splitter](https://www.amazon.com/gp/product/B007F2E188/ref=oh_aui_detailpage_o08_s00?ie=UTF8&psc=1)
7. Wires connect to the breakout board, like [these](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78) 

## Software

1. [The latest Arduino software](http://arduino.cc/en/Main/Software)
2. [The latest Teensyduino software](https://www.pjrc.com/teensy/td_download.html)
3. Firmware for the Teensy
4. PC software to connect to the Teensy and display the controller

#3 and #4 above are included in the release package of RetroSpy. The firmware is located in the `firmware-teensy` folder and is called `firmware-teensy.ino`. Just run RetroSpy.exe to launch the display software.

# Instructions

## Wiring

It is possible to solder jumper wires onto each wire of the extension cable like some other platforms, but since Genesis controllers use a standard DB9 port, we can build a cable with no soldering required.

## Hooking it up

1.  Take the Genesis extension cable, wires, DB9 Breakout Board, DB9 Y cable and optional headers you have acquired and put them together in this configuration:

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/ataricable.jpg)

2. Hook up the breakout board to to your Teensy according to this pinout.

| DB9 Pin | Teensy Digital Pin |
|:-------:|:-------------------:|
|    1    |          7          |
|    2    |          8          |
|    3    |          6          |
|    4    |          20          |
|    5    |    Not Connected    |
|    6    |          21          |
|    7    |          16          |
|    8    |    GND    |
|    9    |         5          |

3. Plug the USB cable into the Teensy.

4. Plug the other end of the USB cable into the display PC.

5. Power on your console.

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

8. Now uncomment the option for `MODE_GENESIS` for controllers or `MODE_GENESIS_MOUSE` for the mouse. Note that `MODE_SNES` is uncommented in this image. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/uncomment.png)

9. Hit the upload button (right pointing arrow) located just under the 'Edit' menu, this will upload and run the software on the Teensy. You will very likely need to push the button on the board in order to program it.  It should look like the following image. Once successfully uploaded, you won't have to upload software again to the Teensy again unless you want to change controller modes. 

![](https://raw.githubusercontent.com/zoggins/RetroSpy/master/docs/tutorial-images/readme_images/upload.png)

10. Run ``RetroSpy.exe``.

11. The selection here should be pretty straightforward, select the 'COMX' port that the Teensy is on, select the controller you are using, select a skin, and hit 'Go'. If everything is hooked up correctly you should see your controller and inputs displaying.
