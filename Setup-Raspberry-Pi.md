A guide to setting up Raspberry Pi

## Requirements

### Essential
* SD Card
    * It is recommended to have an 8GB class 4 SD card, with preinstalled NOOBS.
* Display and connectivity cable
    * Any HDMI monitor should work as a display for the Pi.
* Keyboard and mouse
    * Any standard USB keyboard and mouse will work with Pi.
* Power supply
    * The Pi is powered by a USB Micro power supply.
    * It is required to have a good-quality power supply that can supply at least 2A at 5V.
    * Low current (~700mA) power supplies will work for basic usage, but are likely to cause the Pi to reboot if it draws too much power.

### Optional
* Ethernet (network) cable
    * An Ethernet cable is used to connect Pi to a local network and the internet
* Audio lead
    * Audio cab be played through speakers or headphones using a standard 3.5mm jack
    * No separate audio lead is necessary if HDMI cable is used to connect to a monitor with speakers, as audio can be played directly through the display; but it is possible to connect one if it is preferred to have the audio played through other speakers

## Installation
**New Out Of Box Software (NOOBS)** is an easy operating system installation manager for the Raspberry Pi. It can be downloaded on the Raspberry Pi website ([downloads](raspberrypi.org/downloads))

One the NOOBS zip file is downloaded, its content should be copied to a formatted SD card.

To set up a blank SD card with NOOBS:
* Format an SD card which is 8GB or larger as FAT.
* Download and extract the files from the NOOBS zip file.
* Copy the extracted files onto the SD card, so that these files are at the root directory of the SD card.
* On first boot, the "RECOVERY" FAT partition will be automatically resized to a minimum, and a list of OSes that are available to install will be displayed.

NOTE: Install Raspbian

## Configuration
After installation Raspberry Pi should be configured. Guides to configure Raspberry Pi available on website ([configuration](https://www.raspberrypi.org/documentation/configuration/))

NOTE: Configure Wi-Fi, VNC and SSH connections

## Usage
Examples to help get started with some of the software available in Raspbian available on the Raspberry Pi website ([usage](https://www.raspberrypi.org/documentation/usage/))

## See also
* [Raspberry Pi - Setup](https://www.raspberrypi.org/documentation/setup/)
* [Raspberry Pi - Installation - Noobs](https://www.raspberrypi.org/documentation/installation/noobs.md)