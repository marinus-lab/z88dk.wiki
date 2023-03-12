# Hardware summary

* Z80 @ 3.5Mhz
* 4kb RAM (expandable to 52kb)
* 8kb ROM (Microsoft BASIC)
* 40x24 character mapped display
* Optional AY-3-8190 (via Mini Expander/Micro Expander)
* Optional Hand Controller/joystick pads (via Mini Expander/Micro Expander)

# Classic library support (`+aquarius`)

* [x] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
    * [ ] Redefinable font
    * [ ] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [ ] Inverse attribute
    * [ ] Bold attribute
    * [ ] Underline attribute
* [x] Lores graphics (80x72 and 80x48)
* [ ] Hires graphics
* [x] PSG sound
    * [ ] ETracker (SAA tracker)
    * [ ] PSG Lib (SN76489)
    * [ ] Arkos2 Player (AY)
    * [ ] WYZ Player (AY)
    * [ ] Vortex tracker (AY)
* [x] One bit sound  (on the keyboard speaker)
* [x] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O (MSXDOS + MSXDOS2)
* [ ] Interrupts
* [ ] RS232

## Quick start

    zcc +aquarius -lm -create-app -o adventure adv_a.c

-or-

    zcc +aquarius -clib=ansi -lm -create-app -o adventure adv_a.c

The binary converter (appmake) will create two files: _adventure.caq and adventure.caq


The first one is the BASIC loader, and the second one is the binary block.
They should be loaded in sequence; type **CLOAD**, play the first file, then type **RUN** and play the second one.

NEW:  with the flag "-Cz--audio" and the related appmake options z88dk now creates a single WAV file with a short pause to permit typing "RUN" in the LOAD process.


### Building ROM images

z88dk supports building 8k ROM images for the Aquarius:

    zcc +aquarius world.c -subtype=rom -create-app

The ROM file can then be inserted using the emulator. Depending on the emulator, you may need to reset the machine following insertion.

_Note_ mame loads ROMs by default without expanded RAM. The memory configuration z88dk chooses for the stack causes issues with the ROM screen printer. If you print to console then you must use `-pragma-redirect:fputc_cons=fputc_cons_generic` to switch to the generic console.

## Library support

Lores graphics by default is 80x72, a more evenly sized 80x48 graphical mode is available by linking `-lgfxaq48`

## Emulator notes

Tested under [AquaLite](https://aquarius.je/aqualite/) (Richard Chandler - maintained), MAME, and [Virtual Aquarius](https://www.zophar.net/aquarius/virtual-aquarius.html) (James the Animal Tamer - no longer maintained) 

	- Run the emulator
	- From within the emulator, load the loader:	cload <ENTER>
	- Press <ENTER> then play the "_filename.caq" cassette file (loader)
	- at the "OK" prompt, type RUN <ENTER>
	- Press <ENTER> then play the "filename.caq" cassette file (code)
	- Wait... Then have fun !

Both emulators support the AY-3-8190 and Hand Controller/joystick pads.

# Links

* [(atariage.com) - Yet another Death Star port](http://atariage.com/forums/topic/173559-intellivision-homebrew-istar-wip/)
* [(atariage.com) - Sprite demo for the Mattel Aquarius](http://www.atariage.com/forums/topic/173909-aquarius-sprite-demo-complied-using-the-z88dk-devkit/)
* [(atariage.com) - HW development idea: 320x200-bitmap-graphics-hack !](http://atariage.com/forums/topic/233221-aquarius-320x200-bitmap-graphics-hack/)
* [(atariage.com) - z88dk Aquarius Development](http://atariage.com/forums/topic/220410-aquarius-z88dk-aquarius-development/)
