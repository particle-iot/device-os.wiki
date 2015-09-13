Some key points:

- has the same flash layout as the Photon, so the constraints we hit there also apply here
- has to support the bootloader, DCT and EEPROM libraries, so makes sense to follow those parts from the Photon memory map.
- has to support modular firmware. Unlike the Photon, which had a 256K module due to the 43362A2 firmware, all modules on the Electron will not be larger than 128K. This means the OTA region only needs to be 128k for system modules.
- investigate using diffs to reduce bandwidth even further. This wasn't possible on the Photon due to memory constraints (size of system firmware and OTA buffer.)


Proposed layout:

- Bootloader: 0x8000000 (16k)
- DCT1/DCT2: 0x8004000 (16k+16k)
- EEPROM1: 0x800C0000 (16k)
- EEPROM2: 0x80100000 (64k only 16k used.)

So far this is identical to the Photon. The system modules and application regions are different:

- System part1: 0x8020000 (128k)
- System part2: 0x8040000 (128k)
- System part3: 0x8060000 (128k)
- Application: 0x8080000 (128k)
- Factory Reset/Extended Application: 0x80A0000 (128k)
- OTA region: 0x80C0000 (128k)
- Decompress region: 0x80E0000 (128k)


Design drivers:

- it is unlikely we will need 384K of system firmware. However, having the system firmware split across multiple modules reduces the size of updates - modules that don't change do not need updating. (This becomes moot when differencing is implemented but this is unlikely to be present in the initial offering.)

- The possibility for applications to be 128k or 256k. (This functionality could be backported to the Photon if desired.) A 256k application will overwrite the factory reset image. There is some risk here - if the OTA update fails for a 256k application then the device will enter safe mode. With a 128k application a failed OTA has no consequence other than the application isn't updated - the current application continues to execute. With the risk of the device entering safe mode after a failed 256k application update, this feature will have to be explicitly enabled. 

- With the OTA region needing to be only 128k, we have room for a decompression region. This will allow binary images to be sent using a compression or difference scheme. For compression, the OTA image is simply decompressed to the decompression region.  With differencing, the OTA image is applied with the existing image on the device to a differencing engine and the result written to the decompression region. In both cases, the resulting image in the decompression region is validated before copying to the final location. 

 - For example, updates to a large application are sent as a binary diff. The content sent OTA is just the diff using some appropriate encoding. Once the diff image has been downloaded to 0x80C00000, it is combined with the current application (at 0x80800000) and the result written to 0x80E00000, to produce a new binary image. The image is validated (just as if the image were downloaded in full) and if valid then written to the application region to update the application.
