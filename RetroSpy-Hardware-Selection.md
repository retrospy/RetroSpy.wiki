# Choosing Your Hardware
There are two hardware solutions for using RetroSpy with non-USB-based controllers.  Each has its own pros and cons.
## Option 1: Arduino
### Supported Systems

 - Atari 2600 [joysticks](https://github.com/zoggins/RetroSpy/wiki/Classic-DB9-Controllers-on-Arduino-Getting-Started), [Driving controllers](https://github.com/zoggins/RetroSpy/wiki/Atari-Driving-Controller-on-Arduino-Getting-Started), [Keyboard Controllers](https://github.com/zoggins/RetroSpy/wiki/Atari-Keyboard-Controller-on-Arduino-Getting-Started) and the [Omega Race Booster Grip](https://github.com/zoggins/RetroSpy/wiki/Atari-Omega-Race-Booster-Grip-on-Arduino-Getting-Started)
 - [Mattell Intellivision](https://github.com/zoggins/RetroSpy/wiki/Intellivision-on-Arduino-Getting-Started)
 - [Coleco ColecoVision](https://github.com/zoggins/RetroSpy/wiki/Coleco-ColecoVision-Controllers-on-Arduino-Getting-Started) 
 - Commodore 64/128/+4/Vic-20 [joysticks](https://github.com/zoggins/RetroSpy/wiki/Classic-DB9-Controllers-on-Arduino-Getting-Started)
 - [NES](https://github.com/zoggins/RetroSpy/wiki/NES-on-Arduino-Getting-Started)
 - Amiga CD32 [analog joysticks](https://github.com/zoggins/RetroSpy/wiki/Amiga-Analog-Joysticks-on-Arduino), [mice](https://github.com/zoggins/RetroSpy/wiki/Amiga-Mice-on-Arduino-Getting-Started), [classic Atari-style joysticks](https://github.com/zoggins/RetroSpy/wiki/Classic-DB9-Controllers-on-Arduino-Getting-Started) and [keyboards](https://github.com/zoggins/RetroSpy/wiki/CD32-Keyboard-on-Arduino-Getting-Started)
 - [Sega Master System](https://github.com/zoggins/RetroSpy/wiki/Classic-DB9-Controllers-on-Arduino-Getting-Started)
 - [Commodore 64 Games System](https://github.com/zoggins/RetroSpy/wiki/Classic-DB9-Controllers-on-Arduino-Getting-Started)
 - [NEC TurboGraphx-16](https://github.com/zoggins/RetroSpy/wiki/TurboGrafx-16-PC-Engine-on-Arduino-Getting-Started)
 - [Atari 7800](https://github.com/zoggins/RetroSpy/wiki/Atari-Omega-Race-Booster-Grip-on-Arduino-Getting-Started)
 - [Sega Genesis](https://github.com/zoggins/RetroSpy/wiki/Genesis-on-Arduino-Getting-Started)
 - [SNK Neo Geo](https://github.com/zoggins/RetroSpy/wiki/Neo-Geo-on-Arduino-Getting-Started)
 - [SNES](https://github.com/zoggins/RetroSpy/wiki/SNES-on-Arduino-Getting-Started)
 - [Philips CD-i](https://github.com/zoggins/RetroSpy/wiki/CDi-on-Arduino-Getting-Started)
 - [3DO](https://github.com/zoggins/RetroSpy/wiki/3DO-on-Arduino-Getting-Started)
 - Atari Jaguar [Standard and Pro controllers](https://github.com/zoggins/RetroSpy/wiki/Jaguar-on-Arduino-Getting-Started)
 - [Sega Saturn](https://github.com/zoggins/RetroSpy/wiki/Saturn-on-Arduino-Getting-Started)
 - [Sony PlayStation](https://github.com/zoggins/RetroSpy/wiki/Playstation-1-&-2-on-Arduino-Getting-Started)
 - [Nintendo 64](https://github.com/zoggins/RetroSpy/wiki/N64-on-Arduino-Getting-Started)
 - [Sony PlayStation 2](https://github.com/zoggins/RetroSpy/wiki/Playstation-1-&-2-on-Arduino-Getting-Started)
 - [GameCube](https://github.com/zoggins/RetroSpy/wiki/GameCube-on-Arduino-Getting-Started)

### Pros 
* This is the most tried and true RetroSpy hardware platform.
### Cons
* Will never support Wii, Dreamcast, Amiga CD32 and possibly more controller types down the road.

## Option 2: Teensy 3.5
### Supported Systems
 * [NES](https://github.com/zoggins/RetroSpy/wiki/NES-on-Teensy-Getting-Started)
 * [Sega Genesis](https://github.com/zoggins/RetroSpy/wiki/Genesis-on-Teensy-Getting-Started)
 * [SNES](https://github.com/zoggins/RetroSpy/wiki/SNES-on-Teensy-Getting-Started)
 * [Nintendo 64](https://github.com/zoggins/RetroSpy/wiki/N64-on-Teensy-Getting-Started)
 * [GameCube](https://github.com/zoggins/RetroSpy/wiki/GameCube-on-Teensy-Getting-Started)
 * [Amiga CD32](https://github.com/zoggins/RetroSpy/wiki/Amiga-CD32-on-Teensy-Getting-Started)
 * [Dreamcast](https://github.com/zoggins/RetroSpy/wiki/Dreamcast-on-Teensy-Getting-Started)
 * [Wii](https://github.com/zoggins/RetroSpy/wiki/Wii-on-Teensy-Getting-Started)
 * [Nintendo NES Classic](https://github.com/zoggins/RetroSpy/wiki/Wii-on-Teensy-Getting-Started)
 * [Nintendo SNES Classic](https://github.com/zoggins/RetroSpy/wiki/Wii-on-Teensy-Getting-Started)

### Pros
* Supports Wii, Dreamcast and Amiga CD32.
* Is capable of supported all controllers that Arduino does in the long term.
### Cons
* Not all of the Arduino supported controller types have been ported to Teensy, yet.
* Slightly more complicated software/hardware setup.

## Make Your Choice
My personal conclusion is that if you don't need Wii, Dreamcast or Amiga CD32 stick with the Arduino. However the Teensy is also good, so if you want to go that route it is also a solid choice.  Click your console's link under the hardware platform you have chosen.
