The Photon/P1 (and future STM32F2 platforms) uses "modular firmware" where the system firmware and application firmware are stored in separate binaries, and can be updated independently.

The Photon/P1 units were programmed in the factory with non-modular firmware ("monolithic"), release RC4. The RC4 firmware doesn't contain our full firmware API, but rather just the functions required to setup WiFi and connect to the cloud. To get the full API, the firmware needs updating.

The initial firmware update is called Update Zero. The the maximum monolithic firmware size is 384K, so update zero must fit within this constraint. 

Update Zero is the system-part1 (256k) and system-part2 (128k) modules padded to their maximum sizes and concatenated. (The module info is tweaked and a CRC appended to make it look like a single 384k module so that it's accepted as an update by the monolithic firmware.)

Over time, system-part2 has grown beyond the 128k limit. To counter this, Update Zero is a minimal build, specified with MINIMAL=y on the command line. This removes non-critical features that were added after the 0.4.0 release, such as HTTP SoftAP support and integrated bootloader update. 

## Building Update Zero

Update Zero is built like this:

```
cd modules
make PLATFORM_ID=XX update-zero
```

This builds a single binary - the location of the binary is given in the make command output.

## Building a combined Application
