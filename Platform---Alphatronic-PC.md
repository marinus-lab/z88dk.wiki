# Hardware summary

* Z80 @ 4 Mhz
* 64k RAM, 24k ROM + 4k chargen
* HD46505SP (aka mc6845) as CRTC

# Compilation

    zcc +alphatro world.c -create-app

The resulting .rom file can be loaded into MAME and run as follows:

    mame64 alphatro -cartridge1 a.rom


#### CP/M mode

    zcc  +cpm -lm -create-app -subtype=alphatro -oPROGRAM program.c

The resulting .img file is a RAW disk image, valid for the xbeaver emulator (for unknown reasons it won't run on MAME).

example on how to alter matmos.cfg:

    board 0xf0 aptflp -geometry 40.2.16.1.256 cpm.img  -geometry 40.2.16.1.256  a.img


# Generic console and graphics modes

The Alphatronic PC supports 40 and 80 column modes and the corresponding lores graphical. You can switch modes using `console_ioctl()` with the following mode values:

* Mode 0: 40x24 text, 80x48 graphics
* Mode 1: 80x24 text, 160x48 graphics

Colour is supported in both modes.

# Screenshots

Running the VT52/generic console test program:

![](images/platform/alphatro_ansivt.png)


# Emulator hints

#### Xbeaver

#### MAME




# Limitations

* Although the machine has 64k RAM, only 16k cartridges can be generated


# Links

* [Manual](http://www.retroarchive.org/hardware/Royal/royal_alphatronic_manual.pdf) - appendices have tech details
* [More technical details](http://81.105.120.101/alphatronic/)
* [Mame Driver](https://github.com/mamedev/mame/blob/master/src/mame/drivers/alphatro.cpp)
* [Thread on bannister.org](https://forums.bannister.org/ubbthreads.php?ubb=showflat&Number=75540&page=1)