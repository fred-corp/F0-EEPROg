# FlipperZero EEPROg

An EEPROM flasher application for FlipperZero, supporting 24Cxx series EEPROMs via I2C.

## Features

- Read EEPROM contents and display in hex format.
- Write data to an address in the EEPROM.
- Load the content of a binary file to the EEPROM.
  - TODO : Add support for auto-incrementing serial number to a specified address.
  - TODO : Add support for generating a UUID and writing it to a specified address.
  - TODO : Store UUID/Serial number pair in a local file for future reference.
  - TODO : Add option to autoload a `.bin` file when a specific EEPROM is detected (e.g. by its I2C address), and/or on GPIO pin state.
- Erase the entire EEPROM.
- TODO : Automatically detect the EEPROM type and size, or verify if the detected type matches the expected one based on user input.

## License & Acknowledgements

Inspired from [@Dr.Mosfet's `24cxxprog`](https://github.com/kamylwnb/24cxxprog) application, which provided a solid base for this project.

Made with ❤️, lots of ☕️, and lack of 🛌  
Published under CreativeCommons BY-SA 4.0

[![Creative Commons License](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)](http://creativecommons.org/licenses/by-sa/4.0/)  
This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).
