This note applies to user application images compiled with the 0.4.0 firmware image schema.

Images compiled for the Core using the present (June 2015) release of 0.3.4 do not contain this information.

## Firmware Image Suffix

Each 0.4.x image has a suffix that looks like this:

![](https://www.dropbox.com/s/kzzxtqcnoyldqqj/module_info_suffix.png?raw=1)

Note that each 2 or 4 byte value is stored in "little-endian" format. This means that the bytes are stored in reverse order to the way we normally write it. For example, the product ID was given as 0x5678, but appears in the image as 7856, with the least significant byte appearing first.

The CRC value is the exception and this is stored in "big-endian" format. The bytes appear in their natural reading order, with most significant byte first and bytes of lower significance following.


## Validating the Image

The image should be validated before use. This is done as follows: 

- compute the CRC-32 checksum of the image, excluding the last 4 bytes
- compare this computed checksum with the value stored in the last 4 bytes of the firmware image
- if the image valid, the checksum values will be identical.


## Finding the location of Product Info

The 2-bytes that are stored before the checksum describe how large the information block is that precedes the checksum. In the example, this is `2800` (little-endian), which in regular notation is 0x0028, or 40 bytes.

This means the product details start 40 bytes before the CRC-32. Since the CRC-32 is always 4 bytes,  this is equivalently 44 bytes before the end of the file.

In the example, the end of the file is offset `0x1272` (4722). Subtracting 44 decimal gives an offset of 4682, or `0x124A` in hex.

The data at that location is `7856` (little-endian) or `0x5678`. In the test firmware the product ID was set to `0x5678`. 

The 2 bytes following are the product version. Here it was set to 0xABCD.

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

Other Offsets

The start of the file also contains an information block. Each item is stored in little-endian format.

- offset 0, 4-bytes: module start address
- offset 4, 4-bytes: module end address
- offset 10, 2-bytes: module version (this is not the same as product version, it relates to the module export functions)
- offset 12, 2-bytes: Platform ID  (6 for Photon)
- offset 14, 1-byte: module function (5 for user firmware)
- offset 15, 1-byte: module index (1 for user firmware)
- offset 16, 1-byte: dependency module function (usually system, 4)
- offset 17, 1-byte: dependency module index (usually 2, so dependency is system-part2)
- offset 18, 1-byte: minimum version of system dependency


## Testing

This [tinker binary](https://www.dropbox.com/s/a7p2ltb0kttkxra/user-part.bin?raw=1) on the Photon can be used for testing implementations product information retrieval.


 
 