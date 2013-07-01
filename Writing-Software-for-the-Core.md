When using the Spark Core software package, you have access to the following libraries:

- *Arduino/Wiring (mostly implemented).* Wiring is the "programming language" that Arduino uses, and is commonly described as the Arduino programming language because of this. We have ported over much of Wiring to our micro-controller (the STM32). See below for which functions have been ported, vs. which ones have not yet been ported but will be by the time we deliver the Core in September.
- *ST Standard Peripheral Library.* ST, the manufacturers of the STM32, have a library called the ST Standard Peripheral Library that lets users write roughly the same code regardless of which ST microcontroller they are using. Experienced embedded systems designers may be most comfortable using these libraries. Please see [ST's documentation](http://www.st.com/st-web-ui/static/active/en/st_prod_software_internet/resource/technical/software/firmware/stsw-stm32054.zip) for more information on these functions.
- *Low level GPIO.* For the daring, you can write low-level code by writing to the various registers included on the STM32 chip. Please see the (STM32 user manual)[http://link-to-stm32-user-manual] for more information.
- *Messaging functions for Spark Cloud API.* Besides the basic Arduino/Wiring code, we've created our own functions for sending messages around on the internet. These functions are documented below.

### Arduino/Wiring functions

(Each of the following functions should be a link to the appropriate documentation on the Arduino site. Also, I don't think I caught everything here, so let's finish fleshing this out)
Functions currently implemented:

- digitalWrite()
- digitalRead()
- analogWrite()
- analogRead()
- Serial.write()
- Serial.read()
- Serial.print()
- Serial.println()

Functions not yet implemented:
- SPI
- I2C
- Additional Serial functions
- Keyboard

There are two Serial ports on the Core: one over USB and one over the TX/RX pins on the Core. To communicate over USB, use Serial (i.e. `Serial.print()`); to communicate over the TX/RX pins, use Serial1 (i.e. `Serial1.print()`).

### Spark Cloud API functions

We have created two additional functions for sending messages through the Spark Cloud: one for handling messages received by the Spark Core (`handleMessage()`) and one for sending messages up to the Spark Cloud (`sendMessage()`). We plan on creating other functions for common use cases (such as calling functions on the Core remotely, or reading variables off of the Core), but for now, this basic messaging protocol is a simple method to handle most of the things you'll want to do.

(Each of the following should provide clear documentation for how the function should be used, its limitations (i.e. number of characters in a message), and example code for how it might be used in a project).

- handleMessage()
- sendMessage()
