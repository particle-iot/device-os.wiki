Take a look at the Spark Core with the USB jack facing up. There are a few important things to be aware of on the board.

### Buttons

NOTE AS OF 12/3/13, THIS IS OUT OF DATE: docs.spark.io + the README FOR THIS REPO LIKELY HAVE MORE UP-TO-DATE INFORMATION

There are two buttons on the Core: the RESET button (on the right, close to the edge of the board by the RST pin) and the USER button (closer to the center, labeled BTN). The RESET button will put the Core in a hard reset, effectively depowering and repowering the microcontroller. This is a good way to restart the application that you've downloaded onto the Core. The USER button serves three functions:

- *Tap* the USER button to put the Core in Smart Config mode to connect the Core to a new Wi-Fi network.
- *Hold* the USER button for two seconds to put the Core in USB-DFU mode to reprogram it over USB.


### LEDs

NOTE AS OF 12/3/13, THIS IS OUT OF DATE: docs.spark.io + the README FOR THIS REPO LIKELY HAVE MORE UP-TO-DATE 
INFORMATION

There are three LEDs on the Core. The right-most LED lights up whenever the Core is powered. The other two LEDs display the current state of the internet connection, as follows:

- Left off: No Wi-Fi connection
- Left flashing: In _Smart Config_ mode
- Left steady on: Connected to local Wi-Fi network
- Right off: No Spark Cloud connection
- Right flashing: Searching for Spark Cloud
- Right steady on: Connected to Spark Cloud
- Both flashing in sync: USB DFU programming mode


### Pins

The Core has 24 pins that you can connect a circuit to. These pins are:

- _RAW_: Connect an unregulated power source here with a voltage between 3.7V and 9V (6V for v0.2.x) to power the Core. If you're powering the Core over USB, this pin should not be used.
- _VCC_: This pin will output a regulated 3.3V power rail that can be used to power any components outside the Core. (Also, if you have your own 3.3V regulated power source, you can plug it in here to power the Core).
- _VDDA_: This is a separate low-noise regulated 3.3V power rail designed for analog circuitry that may be susceptible to noise from the digital components. If you're using any sensitive analog sensors, power them from _VDDA_ instead of from _VCC_.
- _!RST_: You can reset the Core (same as pressing the RESET button) by connecting this pin to GND.
- _GND_: These pins are your ground pins.
- _D0 to D7_: These are the bread and butter of the Spark Core: 8 GPIO (General Purpose Input/Output) pins. They're labeled "D" because they are "Digital" pins, meaning they can't read the values of analog sensors. Some of these pins have additional peripherals (SPI, JTAG, etc.) available, keep reading to find out more.
- _A0 to A7_: These pins are 8 more GPIO pins, to bring the total count up to 16. These pins are just like D0 to D7, but they are "Analog" pins, which means they can read the values of analog sensors (technically speaking they have an ADC peripheral). As with the Digital pins, some of these pins have additional peripherals available.
- _TX and RX_: These pins are for communicating over Serial/UART. TX represents the transmitting pin, and RX represents the receiving pin.

#### PWM Pins

When you want to use the `analogWrite()` function on the Core, for instance to smoothly dim the brightness of LEDs, you need to use pins that have a timer peripheral.  People often call these PWM pins, since what they do is called Pulse Width Modulation.  The Core has 8 PWM pins: A0–A1, A4–A7, D0–D1.