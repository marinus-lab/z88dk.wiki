Platform   Corvette

# Quick start

    zcc +cpm -clib=8080 -subtype corvette -lm -o adventure -create-app adv_a.c

This command will build two files: "adventure.com" and "adventure.kdi", the first is a CPM-executable - you can put it on a disk or disk image, the second is a ready disk image that contains "adventure.com" on it - you can directly use it with your emulator.  This disk image is not bootable.

## Hints for emulators

#### emu80

This emulator may be used under Microsoft Windows, MacOS, and Linux.  Start it, choose platform "ПK8020 Kopвeт", add a boot disk image for drive "A" and optionally a disk image for drive "B".

To run game "adventure" if you have "adventure.kdi" in drive "B" type "B:ADVENTUR".

## Links

[Wikipedia](https://en.wikipedia.org/wiki/Corvette_(computer))

[emu80 emulator](https://github.com/vpyk/emu80v4)

[online emulator](http://sam.ohnopub.net:10006/pk8020/pk8020.z-chat.ru/emulator/)

[zipped boot image](http://litwr2.atspace.eu/corvette/empty-cpm.xz)