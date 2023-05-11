#  Sanyo MBC-200, 225, 1200, 1250

## Classic library support (`+cpm -subtype=mbc200`)

* [x] Native console output
* [x] Native console input
* [ ] ANSI vt100 engine
* [ ] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [ ] Paper colour
    * [ ] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics (partial support)
* [ ] PSG sound
* [x] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [x] File I/O
* [ ] Interrupts
* [ ] RS232

The Sanyo MBC models are CP/M compatible, so the [same base library](Platform---CPM) can be used.

Library extras include the high resolution graphics support (640x400).

![](https://user-images.githubusercontent.com/10224992/235151458-aa3e0854-4eda-4c19-9243-52eb54e195ea.png)

### Command Line

    zcc  +cpm -subtype=mbc200 -create-app program.c

A .imd disc image (and a .COM file) will be created as a result.


### Emulator hints

[MAME](http://www.mamedev.org/) was recently updated and an issue related to the floppy disk access on drive B been solved, and the overall emulation status is better. 


The command line options to boot CP/M and use the created disk image will be something like:

    mame mbc200 -flop1 smbc1200.td0

After the CP/M boot, change the virtual floppy disk image (choose A.IMD).
In the future drive B will be valid on MAME (-flop2 a.imd)

The file A.COM is built together with the packaged A.DSK

# Links

* System disks: http://www.retroarchive.org/maslin/disks/sanyo/index.html
