# Step 0:  What You Need
* [BeagleBone Black Rev C (4G) Single Board Computer Development Board](https://amzn.to/2STs3SX)
* [USB Y Cable for External Hard Drive - USB A to mini B](https://amzn.to/2SY3hB5)
* [MicroSD Card >= 4GB](https://amzn.to/2YHvotK)
* MicroSD Card Reader of some kind, like [this](https://amzn.to/31aNj9I)
* (May Be Necessary) [1 or 2 USB Extension Cables](https://amzn.to/2YxBxZj)
* (May Be Necessary) [Ethernet cable](https://amzn.to/2Zpo3fq)
* (For original Xbox only) [USB Adapter Cable for Xbox](https://amzn.to/2LViIJr)
* (For original Xbox only) [Xbox Controller to PC USB Adapter Cable](https://amzn.to/2YFsJAo)
* (For Neo Geo Mini only) [USB C Adapter Hi-Speed USB USB-A 3.0 to USB Type C](https://www.amazon.com/gp/product/B07SH1KPY6)
* (For Neo Geo Mini only) [USB Type-C to USB 3.1 Gen1 Female Adapter Cable](https://www.amazon.com/gp/product/B01GGKYYT0)
* (Optional) [BeagleBone Black Transparent Case](https://amzn.to/2LS7sh2)

**NOTE**:  A [SeeedStudio BeagleBone Green](https://www.amazon.com/SeeedStudio-BeagleBone-Ethernet-USB-Graphics-Accelerator/dp/B01AIC5AP4) has been confirmed to work and is cheaper than the Black, but I haven't gotten a chance to test it myself.  The instructions are the same as the Black, but obviously you would need a different case and a USB A to micro B cable, instead of a mini B.

# Step 1: Install the latest RetroSpy OS image

## Step 1a: Download the latest software image
Download the lastest RetroSpy image from [here](https://github.com/zoggins/RetroSpy/releases/latest).  The file you download will have an .img.xz extension. This is a compressed sector-by-sector image of the SD card.

## Step 1b: Install SD card programming utility
Download and install [Etcher](https://etcher.io/).

<img src="https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/download-etcher.png" width="400"><br>
<img src="https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/install-etcher.png" width="400">

## Step 1c: Connect SD card to your computer
Use your computer's SD slot or a USB adapter to connect the SD card to your computer.

## Step 1d: Write the image to your SD card
Use Etcher to write the image to your SD card. Etcher will transparently decompress the image on-the-fly before writing it to the SD card.

## Step 1e: Eject the SD card
Eject the newly programmed SD card.

## Step 1f: Boot your board off of the SD card
Insert the SD card into your powered-down board, hold down the USER/BOOT button and apply power via the USB cable that came with the board.  You should continue to hold the USER/BOOT button for 5 to 7 seconds and then release it.  The USR LEDs blink during this process.  Flashing can take about 30 to 40 minutes. When this process is finished, all four USR LEDs will be off.

![](https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/466788.image1.jpg)

## Step 1g: Unplug your board

## Step 1h: Remove the SD card from your board

If you don’t remove the microSD card the next time you boot your BeagleBone Black, or if you remove the microSD card while the flashing process is occurring, your eMMC memory can get corrupted and your BeagleBone Black won’t boot. If the card does become corrupt, you have to repeat this process to flash your BeagleBone’s eMMC memory properly.

# Step 2:  Hook everything up

Hook everything up according to the picture below.

![](https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/black_hookup.png)

### A. Power 
This can be a USB port on your computer or a wall plug like a cell phone charger.

### B. Console

### C. Controller

### D. Ethernet

# Step 3: Find your IP

Unfortunately finding the IP of your board is more art than science. Theoretically, the board should be broadcasting itself as beaglebone.local on your network, but it seems somewhat flakey.  You can test whether its reachable by opening cmd in windows and pinging the hostname, by running: 

> ping -4 beaglebone.local

![](https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/ping.png)

If ping doesn't work we will need to find the IP another way.  If you have another means to figure it out, like finding it via your router, go for it.  Otherwise download and install [Angry IP Scanner](https://angryip.org/download/#windows).  Once installed open the program and start a scan.  In the scan results you are looking for the IP associated with beaglebone.local.

![](https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/ipscanner.png)

If you cannot find it in the scan then we will have to find another way, but I am hoping these two methods are sufficient.  Feel free to reach out to me if you still cannot find the IP of your board on your network.

Regardless of how you found it, note the current IP of the board.  

**NOTE**: Routers tend to reassign the same IP for the same device between reboots, but this is a step you may have to repeat in the future if your router assigns a different IP to the board.

# Step 4: Starting up RetroSpy
Each system currently has its own quirks (due to the fact that I cobbled all this together in about a week).  So follow the links to the system you are trying to spy on: [Nintendo Switch](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-Switch), [PlayStation Classic](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-PlayStation-Classic), [Microsoft Xbox 360](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-Xbox-360), [Microsoft Xbox](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-Xbox), [Sega Genesis Mini](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-Genesis-Mini), [The C64 Mini](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-the-C64-Mini), [Neo Geo Mini](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-the-Neo-Geo-Mini), [PlayStation 3](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-PS3) or [PlayStation 4](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-PS4).