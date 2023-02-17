# Machine Specifications

* CPU: Z80 @ 3.57Mhz
* VDP: TMS99x8, 16k VRAM
* PSG: AY-3-8910
* RAM: 64k
* ROM: 4k/8k IPL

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
* [x] Hardware joystick
* [ ] File I/O
* [x] Interrupts
* [ ] RS232

Code is shared between the native target and CP/M subtype. Both versions are working correctly.

# Compilation

    zcc +nabu world.c -create-app

A .nabu file will be generated which can be transferred using a Nabu internet gateway. The stack location defaults to `$ff00` but can be adjusted using `-pragma-define:REGISTER_SP=nnnn`.

# CP/M target

## Hardware takeover (`-subtype=nabu`)

The Nabu can also run as a CP/M machine, and configuration is available by compiling with: `zcc +cpm -subtype=nabu -create-app`. With this configuration a raw disc image suitable for usage in mame is generated.

The disc based CP/M has a few issues in the BDOS which can cause odd effects when the BDOS is used to read the keyboard and z88dk graphics are being used. To mitigate this, this compilation mode reads the keyboard hardware directly and bypasses the bdos.

## Cooperating with BDOS (`-subtype=nabubdos`)

Should you wish to compile generically for CP/M but create a Nabu disc, use the `-subtype=nabubdos` option. With this option no Nabu hardware extensions are available out of the box. In particular, the HCCA, VDP and Keyboard interrupts are not hooked.

## Cooperating with BDOS (`-subtype=naburn`)

Should you wish to compile generically for CP/M but create a disc image suitable for use with Cloud CP/M, use the `-subtype=naburn` option. With this option no Nabu hardware extensions are available out of the box. In particular, the HCCA, VDP and Keyboard interrupts are not hooked.

# Mame usage

To start Mame in CP/M mode:

     mame -window nabupc -option1 fdc -flop1 ~/leo1.img -bios ver14 -flop2 ~/z88dk/a.img

To start Mame in non-CP/M mode and use a gateway:

     mame -window nabupc -hcca null_modem -bitb socket.127.0.0.1:5816

This has been successfully tested using [NabuNetworkEmulator](https://github.com/GryBsh/NabuNetworkEmulator)


# Support 

The NabuPC uses a [TMS99x8](Classic-TMS9918) and such, many MSX examples will work.

The WYZ and VT2 PSG engines are supported by this target.

## Retronet

The retronet functionality is available in `<arch/nabu/retronet.h>`, low-level HCCA access is available in `<arch/nabu/hcca.h>`. Access to the HCCA port is driven by interrupts.

# Links

* [Resources](https://nabu.ca)
* [Nabu Mame Thread](https://forum.vcfed.org/index.php?threads/nabu-pc-emulation-under-mame.1241092/) - details on usage of Mame
