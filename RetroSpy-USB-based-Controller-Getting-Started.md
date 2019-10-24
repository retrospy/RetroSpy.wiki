# Supported Consoles

* Microsoft Xbox
* Microsoft Xbox 360
* _COMING SOON_ PlayStation 3
* _COMING SOON_ PlayStation 4
* Nintendo Switch
* Sony PlayStation Classic
* The C64 Mini
* Neo Geo Mini
* Sega Genesis Mini

# Known Issues
* Memory cards and the Xbox Communicator are not currently supported for original Xbox on the controller being spied on.
* Xbox currently requires RetroSpy to be closed and reopened after loading a game from the dashboard.
* Xbox 360 requires a specific startup sequence to correctly work, which is outlined later.
* Some Non-Pro Switch controllers do not seem to work 100% of the time.  Closing and restarting RetroSpy will usually get them connected if you encounter a problem.
* Connecting to the PS3 is a bit tricky, sometimes it takes a few tries.
* 8BitDo SN30 Pro USB (not the Pro+) has issues and will likely not work correctly.  I am currently working this.

# Choosing Your Hardware
There are two hardware solutions for using RetroSpy with USB-based controllers/consoles.  Each has its own pros and cons.
## Option 1: Beaglebone Black/Green
### Pros 
* Requires no additional configuration once the firmware is loaded.
### Cons
* Requires a wired ethernet connection on the same network as the display computer.

## Option 2: Beaglebone Green Wireless
### Pros
* No wired Ethernet connection required, wireless connectivty on the same network as the display computer is required instead.
### Cons
* The initial setup of the wireless networking is currently a highly manual error prone process.

## Make Your Choice
My personal conclusion is that if you have the wired Ethernet connection go with the Beaglebone Black because it is a simpler solution, but choose what fits your situation the best. 

* Click [here](https://github.com/zoggins/RetroSpy/wiki/Beaglebone-Black-Getting-Started) for Option 1.
* Click [here](https://github.com/zoggins/RetroSpy/wiki/Beaglebone-Green-Wireless-Gettting-Started) for Option 2.
