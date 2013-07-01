When using the Spark Core software package, you have access to the following libraries:

- *[Arduino](http://arduino.cc/en/Reference/HomePage)/[Wiring](http://wiring.org.co/reference/) (partially implemented).* Wiring is the "programming language" that Arduino uses, and is commonly described as the Arduino programming language because of this. We have ported over much of Wiring to our micro-controller (the STM32). See below for which functions have been ported, vs. which ones have not yet been ported but will be by the time we deliver the Core in September.
- *[Newlib](http://sourceware.org/newlib/).* C library for embedded systems.  This provides, for example, the standard functions for dealing with strings and math.
- *ST Standard Peripheral Library.* ST, the manufacturers of the STM32, have a library called the ST Standard Peripheral Library that lets users write roughly the same code regardless of which ST microcontroller they are using. Experienced embedded systems designers may be most comfortable using these libraries. For the daring, you can write low-level code by writing 1s & 0s directly to the STM32 registers. Please see the [STM32F10x Reference Manual](http://www.st.com/web/en/resource/technical/document/reference_manual/CD00171190.pdf) for more information.
- *Messaging functions for Spark Cloud API.* Besides the basic Arduino/Wiring code, we've created our own functions for sending messages around on the internet. These functions are documented below.

### Arduino/Wiring functions

Functions currently implemented, with links to the Arduino docs:

- [pinMode()](http://arduino.cc/en/Reference/PinMode)
- [digitalWrite()](http://arduino.cc/en/Reference/DigitalWrite)
- [digitalRead()](http://arduino.cc/en/Reference/DigitalRead)
- [analogWrite()](http://arduino.cc/en/Reference/AnalogWrite)
- [analogRead()](http://arduino.cc/en/Reference/AnalogRead)
- [Serial.write()](http://arduino.cc/en/Serial/Write)
- [Serial.read()](http://arduino.cc/en/Serial/Read)
- [Serial.print()](http://arduino.cc/en/Serial/Print)
- [Serial.println()](http://arduino.cc/en/Serial/Println)

Functions not yet implemented:

- SPI
- I2C
- Additional Serial functions
- Keyboard
- Mouse

There are two Serial ports on the Core: one over USB and one over the TX/RX pins on the Core. To communicate over USB, use Serial (i.e. `Serial.print()`); to communicate over the TX/RX pins, use Serial1 (i.e. `Serial1.print()`).

### Spark Cloud API functions

We have created two additional functions for sending messages through the Spark Cloud: one for handling messages received by the Spark Core (`handleMessage()`) and one for sending messages up to the Spark Cloud (`sendMessage()`). We plan on creating other functions for common use cases (such as calling functions on the Core remotely, or reading variables off of the Core), but for now, this basic messaging protocol is a simple method to handle most of the things you'll want to do.

(Each of the following should provide clear documentation for how the function should be used, its limitations (i.e. number of characters in a message), and example code for how it might be used in a project).

- handleMessage()
- sendMessage()