# Overview
This project will be used to replace media keys typically found in a large number of mechanical keyboards. The keyboard I currently use does not have the spare keys to assign to that function so using a modular board to add this functionality will be something useful that will also increase my linux knowledge and skillset. 

The main components used will be a rotary encoder with 5 buttons, at least 3 of which will be coded to the following: Mute/unmute, volume up, volume down. The rotary spin pulse event will also be coded to volume up/down as appropriate. For simplicity and wider use of the device, it will be a general USB keyboard style HID compliant device that will work across linux and windows operating systems. (my desktop is a dual boot system)

All hardware will be sourced from existing supplies I have, or sourced from an online retailer such as adafruit. 

# Hardware Platform
This project will be developed on a Buildroot development system.

# Open Source Projects Used
TBD - looking to utilize structure of existing examples but create my own software
* [Adafruit_CircuitPython_seesaw](https://github.com/adafruit/Adafruit_CircuitPython_seesaw)
* * The above is the firmware for the I2C encoder translator to abstract encoder 

# Previously Discussed Content
* Daemon threads
* Startup Scripts
* Char driver development

# New content used
* HID compliant driver structure
* OS agnostic functionality
* OS interaction (media keys)

# Shared Material
N/A

# Source Code Organization
Buildroot repository will be hosted in this repo
Application code will be hosted in https://github.com/vinnyaa/final-project-assignment-vinnyaa

# Group Overview
This project will be completed by one individual, Vincent Anderson

# Team project members:
Vincent Anderson

# Schedule page:
TBD