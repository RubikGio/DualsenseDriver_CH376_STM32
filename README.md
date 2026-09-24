# DualsenseDriver CH376 STM32

This is a project I developed for my university coursework. The goal was to establish communication between a DualSense controller and an STM32 board. Since the STM32F3 Discovery does not feature USB OTG ports, I opted for an external chip capable of acting as a USB Host (similar to a PC).

This project was made possible in part thanks to insights provided by GitHub user "**nondebug**" and their repository "dualsense": _https://github.com/nondebug/dualsense_.

# Disclaimer: Language in Code / Note on Italian Comments
**Please note**: Parts of the source code, including comments, variable names, and hardware configuration notes, are written in Italian, as this project was originally submitted for an Italian academic course.

# Implemented Features 
My objective was to implement essential features, such as controlling the LEDs on the controller (sending an OUTPUT Report) and reading all INPUT Reports received from the DualSense.

Hardware configurations for SPI communication can be found in [ConfigCH376](ConfigCH376.png). The operational codes used throughout the project refer to the official datasheets [CH376](CH376.pdf) and [CH376DS2](CH376DS2.PDF) , which are well-documented.

# Future Work 
It would be interesting to develop a more generic DualSense driver for this kind of hardware setup. If anyone is interested in collaborating or expanding on this, feel free to reach out!

# Usefulness / Learning Value 
This project serves as a great starting point for beginners to understand how a custom driver and a minimal USB stack function under the hood, as everything was built from scratch (even though tailored specifically for the DualSense).
