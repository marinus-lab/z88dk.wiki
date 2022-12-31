# Machine Specifications

* CPU: Z80 @ 3.5Mhz
* VDP: TMS9918, 16k VRAM
* PSG: AY-3-8910
* RAM: 64k
* ROM: 2/4k IPL

## Classic library support (`+nabu`)

* [ ] Native console output
* [x] Native console input
* [x] ANSI vt100 engine
* [x] Generic console
    * [x] Redefinable font
    * [x] UDG support
    * [x] Paper colour
    * [x] Ink colour
    * [x] Inverse attribute
    * [x] Bold attribute
    * [x] Underline attribute
* [ ] Lores graphics
* [x] Hires graphics
* [x] PSG sound
* [ ] One bit sound
* [ ] Inkey driver
* [ ] Hardware joystick
* [ ] File I/O
* [x] Interrupts
* [ ] RS232

_This target is still being brought up_

Code is shared between the native target and CP/M subtype.

# Compilation

    zcc +nabu world.c -create-app

A .nabu file will be generated which can be transferred using the Nabu internet gateway. The stack location defaults to `$1400` but can be adjusted using `-pragma-define:REGISTER_SP=nnnn`.

# CP/M target

The Nabu can also run as a CP/M machine, and configuration is available by compiling with: `zcc +cpm -subtype=nabu -create-app`. With this configuration a raw disc image suitable for usage in mame is generated.

# Mame usage

To start Mame in CP/M mode:

     mame -window nabupc -option1 fdc -flop1 ~/leo1.img -bios ver14 -flop2 ~/z88dk/a.img

# Support 

The VDP used by the NabuPC the same as the one in the MSX, as such many MSX examples will work. 

The WYZ and VT2 PSG engines are supported by this target.


# Links

* [Resources](https://nabu.ca)
