# Install Visual Studio Code
- Before starting to edit Marlin, we recommend that you install a good code editor - Visual Studio Code. You can even compile Marlin directly from it.

- Visual Studio Code can be freely downloaded, after you have edited Marlin and the necessary parameters,you can compile it and upload your new firmware to the printer.

- How to install Visual Studio Code and PlatformIO,edit and compile marlin,you can find from [marlinfw.org](https://marlinfw.org/docs/basics/install_platformio_vscode.html)

# Download Marlin
After install VScode, you should download the Marlin source code. There are three ways to get Marlin source code.

- You can download the version of MKS from here [Mks-Robin-Nano-Marlin2.0-Firmware](https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware)

# Configure and compile
- IF you download the version from MKS path
  - You needn change it
    - Platformio.ini file: Set default_envs = mks_robin_e3p
    - Configuration.h file: 
      - Set #define SERIAL_PORT -1
      - Enable and set #define SERIAL_PORT_2 3  //for USB connect
      - Set #define MOTHERBOARD BOARD_MKS_ROBIN_E3P

- You can configure the firmware with the desired parameters, [Reference documents](https://marlinfw.org/docs/configuration/configuration.html)

# Update marlin firmware
- After compile marlin firmware, copy "**Robin_e3p.bin**" file and **assets** folder to root directory of TF card [from: Marlin -> .pio - > build -> mks_robin_e3p]

- Reset or repower on update firmware