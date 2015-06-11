This note applies to user application images compiled with the 0.4.0 firmware image schema.

Images compiled for the Core using the present (June 2015) release of 0.3.4 do not contain this information.


## Example Firmware Image

This 0.4.2 [tinker binary](https://www.dropbox.com/s/a7p2ltb0kttkxra/user-part.bin?raw=1) on the Photon can be used for testing implementations of algorithms discussed here.

The firmware sources contained these declarations in `application.cpp` which set the product co-ordinates:

```
PRODUCT_ID(0x5678);
PRODUCT_VERSION(0xABCD);
```

These product details were given in hex to make a direct correlation with what appears in the hex dump of the firmware image. It's not a requirement, and the numbers could equally have been given in decimal.


## Firmware Image Suffix

When the user compiles a firmware image, a block of information is appended to the file. The block looks like this:

![](https://www.dropbox.com/s/kzzxtqcnoyldqqj/module_info_suffix.png?raw=1)

(this shows the last few lines of the hex dump produced using `xxd firmware.bin`)

Note that 2 or 4 byte values are stored in "little-endian" format. This means that the bytes are stored in reverse order to the way we normally write it. For example, the product ID was given as 0x5678, but appears in the image as '7856', with the least significant byte appearing first.

The CRC value is the exception and this is stored in "big-endian" format. The bytes appear in their natural reading order, with most significant byte first followed by bytes of lesser significance.


## Validating the Image

The firmware image should be validated before use. This is done as follows: 

- compute the CRC-32 checksum of the image, excluding the last 4 bytes (so bytes 0 through N-4, where N is the length of the file.)
- compare this computed checksum with the value stored in the last 4 bytes of the firmware image
- if the image valid, the checksum values will be identical.


## Finding the location of Product Info

The 2-bytes stored before the checksum describe how large the information block is that precedes the checksum. It tells you the location of the information block as number of bytes bytes before the CRC-32. Since the CRC-32 is always 4 bytes, add 4 to this to get the offset from the end of the file.

> In the example, the 2-bytes before the checksum is `2800` (little-endian), which in regular notation is 0x0028, or 40 bytes.

> This means the product details start 40 bytes before the CRC-32. Since the CRC-32 is always 4 bytes,  this is equivalently 44 bytes before the end of the file.

> The end of the file is offset `0x1272` (4722 decimal). Subtracting 44 decimal gives an offset of 4682, or `0x124A` in hex. The data at that location is `7856` (little-endian) or `0x5678`. In the firmware image, the product ID was set to `0x5678`. 

Following from the product ID, the next 2 bytes are the product version. 

> In the example, the product version reads 'cdab' (little-endian). This corresponds to the version of `0xABCD` that the firmware was compiled with.

NB: the product details is only available if the length of the information block is 40 or greater.

To sum up, the algorithm to find the product ID is:

```
function two_bytes_at(file, offset) {
   return file[offset] + (file[offset+1]*256)
}

firmware = ...   // the firmware file
file_length = length(firmware)
info_block_size = two_bytes_at(firmware, file_length-4)

if (info_block_size>=40) {
  product_info_offset =  file_length-4-info_block_size
  product_id = two_bytes_at(firmware, product_info_offset)
  product_version = two_bytes_at(firmware, product_info_offset+2)
}
```

## Deets at the Start of the Firmware

The start of the firmware image also contains an information block. Each item is stored in little-endian format.

- offset 0, 4-bytes: module start address
- offset 4, 4-bytes: module end address
- offset 10, 2-bytes: module version (this is not the same as product version, it relates to the module export functions)
- offset 12, 2-bytes: Platform ID  (6 for Photon)
- offset 14, 1-byte: module function (5 for user firmware)
- offset 15, 1-byte: module index (1 for user firmware)
- offset 16, 1-byte: dependency module function (usually system, 4)
- offset 17, 1-byte: dependency module index (usually 2, so dependency is system-part2)
- offset 18, 1-byte: minimum version of system dependency

With user firmware binaries, the information appears at the offsets given above. However, in system firmware binaries, the information appears offset by 388 bytes. This is to make room for the Interrupt Vector table that must appear at the start of the binary.

### Deets at the End of Firmware

Offsets are given from the end. Multibyte values are stored starting at the offset address and subsequent bytes stored at the next higher address (as usual)

- offset 0, end of file
- offset -4, 4-bytes: CRC-32 (in bit-endian order)
- offset -6, 2-bytes: size of suffix block (little endian, and all following are LE.)
- offset -38, 32-bytes: UUID of the binary
- offset -40, 2-bytes: reserved (zero)

When the size of the suffix block is >= 40, we have these additional elements:
- offset -42, 2-bytes: product version
- offset -44, 2-bytes: product id
 