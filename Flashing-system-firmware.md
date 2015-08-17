(In a future release, this will be supported by the particle-cli. These instructions are a stand-in until it's a supported feature in particle-cli.)


Updating system firmware:

- download the `system-part1` and `system-part2` files for your device (Photon/P1) from the [github releases page](https://github.com/spark/firmware/releases/)
- Put the device in [DFU mode](http://docs.particle.io/photon/modes/#selecting-various-modes-dfu-mode-device-firmware-upgrade) (flashing yellow LED)
- open a terminal window, change to the directory where you downloaded the files above, and run these commands:

Photon:
```
dfu-util -d 2b04:d006 -a 0 -s 0x8020000 -D system-part1-v0.4.4-rc.3-photon.bin
dfu-util -d 2b04:d006 -a 0 -s 0x8060000:leave -D system-part2-v0.4.4-rc.3-photon.bin
```

P1:
```
dfu-util -d 2b04:d008 -a 0 -s 0x8020000 -D system-part1-v0.4.4-rc.3-p1.bin
dfu-util -d 2b04:d008 -a 0 -s 0x8060000:leave -D system-part2-v0.4.4-rc.3-p1.bin
```



TODO: update with the level of detail described here - https://community.particle.io/t/photon-losing-wifi/12321/6?u=mdma