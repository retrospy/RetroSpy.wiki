# Step 0:  What You Need
* [Seeed Studio BeagleBone Green Wireless](https://www.amazon.com/gp/product/B01GFSDOTY/ref=as_li_ss_tl?ie=UTF8&linkCode=sl1&tag=retrospy-20&linkId=e56d356003a71997216bc78af9d30c72&language=en_US)
* [USB Y Cable for External Hard Drive - USB A to micro B](https://www.amazon.com/gp/product/B0047AALW6/ref=as_li_ss_tl?ie=UTF8&psc=1&linkCode=sl1&tag=retrospy-20&linkId=902a3c6226b5baa50e693a4e7e261134&language=en_US)
* [MicroSD Card >= 4GB](https://amzn.to/2YHvotK)
* MicroSD Card Reader of some kind, like [this](https://amzn.to/31aNj9I)
* (May Be Necessary) [1 or 2 USB Extension Cables](https://amzn.to/2YxBxZj)
* (For original Xbox only) [USB Adapter Cable for Xbox](https://amzn.to/2LViIJr)
* (For original Xbox only) [Xbox Controller to PC USB Adapter Cable](https://amzn.to/2YFsJAo)
* (Optional) [BeagleBone Green Wireless Transparent Case](https://www.amazon.com/gp/product/B07983DFVH/ref=as_li_ss_tl?ie=UTF8&psc=1&linkCode=sl1&tag=retrospy-20&linkId=e9e2558834819cf2bb3963a4f4ab221d&language=en_US)

# Step 1: Install the antenna

The "plugs" are really tiny, but press the antenna into the connectors on your board.

![](https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/antenna.png)

# Step 2: Install the latest RetroSpy OS image

## Step 2a: Download the latest software image
Download the lastest RetroSpy image from [here](https://github.com/zoggins/RetroSpy/releases/latest).  The file you download will have an .img.xz extension. This is a compressed sector-by-sector image of the SD card.

## Step 2b: Install SD card programming utility
Download and install [Etcher](https://etcher.io/).

<img src="https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/download-etcher.png" width="400"><br>
<img src="https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/install-etcher.png" width="400">

## Step 2c: Connect SD card to your computer
Use your computer's SD slot or a USB adapter to connect the SD card to your computer.

## Step 2d: Write the image to your SD card
Use Etcher to write the image to your SD card. Etcher will transparently decompress the image on-the-fly before writing it to the SD card.

## Step 2e: Eject the SD card
Eject the newly programmed SD card.

## Step 2f: Boot your board off of the SD card
Insert the SD card into your powered-down board, hold down the USER/BOOT button and apply power via the USB cable that came with the board.  You should continue to hold the USER/BOOT button for 5 to 7 seconds and then release it.  The USR LEDs blink during this process.  Flashing can take about 30 to 40 minutes. When this process is finished, all four USR LEDs will be off.

![](https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/466788.image1.jpg)

## Step 2g: Unplug your board

## Step 2h: Remove the SD card from your board

If you don’t remove the microSD card the next time you boot your BeagleBone Black, or if you remove the microSD card while the flashing process is occurring, your eMMC memory can get corrupted and your BeagleBone Black won’t boot. If the card does become corrupt, you have to repeat this process to flash your BeagleBone’s eMMC memory properly.

# Step 3:  Setup WiFi

# Step 4:  Hook everything up

Hook everything up according to the picture below.

![](https://github.com/zoggins/RetroSpy/blob/master/docs/tutorial-images/green_hookup.png)

### A. Power 
This can be a USB port on your computer or a wall plug like a cell phone charger.

### B. Console

### C. Controller

# Step 5: Find your IP

# Step 6: Starting up RetroSpy
Each system currently has its own quirks (due to the fact that I cobbled all this together in about a week).  So follow the links to the system you are trying to spy on: [Nintendo Switch](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-Switch), [PlayStation Classic](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-PlayStation-Classic), [Microsoft Xbox 360](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-Xbox-360) or [Microsoft Xbox](https://github.com/zoggins/RetroSpy/wiki/Starting-up-RetroSpy-for-Xbox).