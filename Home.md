Welcome to the TTGO-T-Beam-LoRa-APRS wiki!

# General informations
This project has been forked from SQ9MDD repository (https://github.com/SQ9MDD/TTGO-T-Beam-LoRa-APRS) and few functions are constantly added following issues or suggestions

# Installing the firmware
Multiple ways are possible to download firmware:

## Installing from BIN file (thanx SP6VWX)
1. Download the appropriate binary file for your board from: https://github.com/SQ9MDD/TTGO-T-Beam-LoRa-APRS/releases
2. Download current version of the esphome-flasher tool from: https://github.com/esphome/esphome-flasher/releases
3. Connect your board to your USB port and open ESPHome Flasher.
4. If your board is not showing under Serial Port then you likely need to install the drivers for the CP210X serial chip. In Windows you can check by searching “Device Manager” and ensuring the device is shown under “Ports”.
5. In ESPHome Flasher, refresh the serial ports and select your board's serial port.
6. Browse to the downloaded firmware and select the correct firmware based on the board type.
7. Select/Press Flash ESP.

Once complete, “Done! Flashing is complete!” will be shown for configurations please keep reading

## Installing from source
1. Clone Git repo to any folder of your PC
2. Download and install "Visual Studio Code"
3. Open "Visual Studio Code" and add "PlatformIO" plugin
4. Open "PlatformIO" and click on "Import Arduino Project"
5. In the top part of the window choose youy board then browse to cloned repo and click "import"
6. In the left column click on the ANT-shaped icon, choose your board and click on "Upload". COM port should be detected automatically
Wait for procedure to finish and keep reading

# Configuring parameters
