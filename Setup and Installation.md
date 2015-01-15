# Installation
## Basic Requirements
* 2x the size of the songs Disk Space
* A Linux based computer
* A Local Area Network

## Instructions
1. Make sure you have the following packages installed:
    * GCC / G++
    * FFMPEG
    * sqLite3-devel
    * SFML-devel
    * ncurses
2. Figure out where you want to install it. Remember this directory path.
3. Put all the songs you are going to play on the server in a certain directory. Remember this path.
4. Run the install script (./install.sh INSTALL_DIRECTORY SONG_SEARCH_DIR).
    * INSTALL_DIRECTORY is where you wish to install it
    * SONG_SEARCH_DIR is the directory where it should search for the songs
    * EX: ./install.sh ~/HolidayLights ~/Music
5. Follow the on screen prompts

# Set up

This is how to set up and configure the devices.
## Arduino

There's a sketch to set up an arduino right in the repository under the arduino folder. This sketch requires the Arduino Ethernet library.

1. You'll need:
    * An Arduino (UNO or MEGA)
    * An Ethernet shield for the Arduino of your choice.
    * A local area network
2. Attach the ethernet shield to the Arduino.
3. You'll need to modify the sketch for your network.
4. Configure your local network to suit the settings in each sketch variant.
5. Upload to arduino and connect arduino to light control(Relay) board.


