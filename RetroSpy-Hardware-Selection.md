# Choosing Your Hardware
There are two hardware solutions for using RetroSpy with non-USB-based controllers.  Each has its own pros and cons.
## Option 1: Arduino
### Supported Systems
 * [NES](https://github.com/zoggins/RetroSpy/wiki/NES-on-Arduino-Getting-Started)
 * [SNES](https://github.com/zoggins/RetroSpy/wiki/SNES-on-Arduino-Getting-Started)
 * [Nintendo 64](https://github.com/zoggins/RetroSpy/wiki/N64-on-Arduino-Getting-Started)
 * [GameCube](https://github.com/zoggins/RetroSpy/wiki/GameCube-on-Arduino-Getting-Started)
### Pros 
* This is the most tried and true RetroSpy hardware platform.
### Cons
* Will never support Wii, Dreamcast, Amiga CD32 and possibly more controller types down the road.

## Option 2: Teensy 3.5
### Supported Systems
 * [NES](https://github.com/zoggins/RetroSpy/wiki/NES-on-Teensy-Getting-Started)
 * [SNES](https://github.com/zoggins/RetroSpy/wiki/SNES-on-Teensy-Getting-Started)
 * [Nintendo 64](https://github.com/zoggins/RetroSpy/wiki/N64-on-Teensy-Getting-Started)
 * [GameCube](https://github.com/zoggins/RetroSpy/wiki/GameCube-on-Teensy-Getting-Started)
 * [Amiga CD32](https://github.com/zoggins/RetroSpy/wiki/Amiga-CD32-on-Teensy-Getting-Started)
 * [Dreamcast](https://github.com/zoggins/RetroSpy/wiki/Dreamcast-on-Teensy-Getting-Started)
 * [Wii](https://github.com/zoggins/RetroSpy/wiki/Wii-on-Teensy-Getting-Started)
### Pros
* Supports Wii, Dreamcast and Amiga CD32.
* Is capable of supported all controllers that Arduino does in the long term.
### Cons
* Not all of the Arduino supported controller types have been ported to Teensy, yet.
* Slightly more complicated software/hardware setup.

## Make Your Choice
My personal conclusion is that if you don't need Wii, Dreamcast or Amiga CD32 stick with the Arduino. However the Teensy is also good, so if you want to go that route it is also a solid choice.  Click your console's link under the hardware platform you have chosen.
