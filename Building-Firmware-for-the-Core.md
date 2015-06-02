> Please Note: This is old documentation and possibly out of date. For the latest instructions on building, please see [README.md](../../blob/master/README.md) in the repository.

### Step 1: Install dependencies

- Install the latest GCC (GNU Compiler Collection) for ARM Cortex processors:
  https://launchpad.net/gcc-arm-embedded
- Install dfu-util.  Mac users can install dfu-util with Homebrew, Linux users may find it in their package manager, and everyone can get it from http://dfu-util.gnumonks.org/index.html
- Windows users: In order for the Core to show up on the dfu list, you need to replace the USB driver with a utility called [Zadig](http://zadig.akeo.ie/). Here is a [tutorial](https://github.com/pbatard/libwdi/wiki/Zadig) on using it.
- Make sure you are able to run `make` from the terminal window.
   In Windows it needs to be explicitly installed.

Make sure all the above are in the PATH, so you can run them from the command line.

### Step 1.5: Beta tester? JTAG?

The cores we sent out to beta testers in June have a memory map that differs from the current master branch of this repository.  **You need to base your builds off the beta-tester-mem-map tag!**

    git checkout beta-tester-mem-map

Then change your device ID to your name (or whatever you like) on line 14 of src/spark_utilities.c.

If you have a JTAG programmer like the STLINK/V2 that works with the STM32 and want to use the latest master, email Zachary.

### Step 2: Compile your code

- Command Line
  1. Clone core-common-lib repo first and change into the build directory
  2. `make clean all`
  3. Change into the core-firmware\build directory
  4. `make clean all`
  5. OR `make clean dependents all` - This should build the dependency : libcore-common-lib.a

- Eclipse

    It is possible to build this repository with Eclipse CDT and the GNU ARM Eclipse Plug-in's
    "CDT GNU Cross Development Tools" component, but the setup process is lengthy, detailed, and complex.
    If you really want to use Eclipse and can't figure it out on your own let us know in the community!

    Here are a few key build settings:
    - In Compiler -> Optimization, "CHECK" the "Function sections", "UNCHECK" the "Data sections".
    - In Linker -> General -> Script file (-T), browse & select linker file "linker_stm32f10x_md_dfu.ld"


### Step 3: Flash your code

1. Enter DFU mode by keeping the BUTTON pressed for > 1sec
2. List the currently attached DFU capable USB devices by running the following command on host: `dfu-util -l`
3. The STM32 boards in usb-dfu mode should be listed as follows:
```
    Found DFU: [1d50:607f] devnum=0, cfg=1, intf=0, alt=0, name="@Internal Flash  /0x08000000/12*001Ka,116*001Kg"
    Found DFU: [1d50:607f] devnum=0, cfg=1, intf=0, alt=1, name="@SPI Flash : SST25x/0x00000000/512*04Kg"
```
4. cd to the core-firmware/build folder and type the below command to program the core-firmware application using dfu-util:
```bash
# BETA TESTERS flash to 0x0800A000
dfu-util -d 0483:df11 -a 0 -s 0x0800A000:leave -D core-firmware.bin

# LATEST MASTER WITH INTEGRATED OTA FIRMWARE UPGRADE CODE, flash to 0x08005000
dfu-util -d 1d50:607f -a 0 -s 0x08005000:leave -D core-firmware.bin
```