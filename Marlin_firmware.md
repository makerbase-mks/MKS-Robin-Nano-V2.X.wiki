# Install Visual Studio Code
- Before starting to edit Marlin, we recommend that you install a good code editor - Visual Studio Code. You can even compile Marlin directly from it.

- Visual Studio Code can be freely downloaded, after you have edited Marlin and the necessary parameters,you can compile it and upload your new firmware to the printer.

- How to install Visual Studio Code and PlatformIO,edit and compile marlin,you can find from [marlinfw.org](https://marlinfw.org/docs/basics/install_platformio_vscode.html)

# Download Marlin
After install VScode, you should download the Marlin source code. There are three ways to get Marlin source code.

- You can download the version of MKS from here [Mks-Robin-Nano-Marlin2.0-Firmware](https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware)

- You can download official marlin from here [Marlin 2.x.x](https://marlinfw.org/meta/download/),
we usually download the firmware LATEST RELEASE, just below the word DOWNLOAD. There, click on the 2.0.x.zip link.

- In the future you can use MKS TOOL to download marlin from here [MKS TOOL](https://baizhongyun.cn/home/mkstoolview),
You can directly configure the firmware with the desired parameters from your browser and download it later.


# Configure and compile
- IF you download official marlin,you need change parameters suitable for MKS Robin Nano V2 board:
    - platformio.ini： "default_envs = **mks_robin_nano35**"
    - Configuration.h: "#define MOTHERBOARD **BOARD_MKS_ROBIN_NANO_V2**"
    - Configuration.h: "#define SERIAL_PORT **-1**" 
    - Configuration.h: "#define SERIAL_PORT_2 **3**" // for communication with USB
    - Configuration.h: "#define TFT_LVGL_UI_SPI" for MKS TS35 display

- IF you download the version from MKS path
    - platformio.ini： "default_envs = **mks_robin_nano35_v2**"
    - Configuration.h: "#define MOTHERBOARD **BOARD_MKS_ROBIN_NANO_V2**"
    - Configuration.h: "#define SERIAL_PORT **-1**" 
    - Configuration.h: "#define SERIAL_PORT_2 **3**" // for communication with USB
    - Configuration.h: Enable "#define TFT_LITTLE_VGL_UI" and "#define SPI_GRAPHICAL_TFT" for MKS TS35 display

- You can configure the firmware with the desired parameters, [Reference documents](https://marlinfw.org/docs/configuration/configuration.html)

# Update marlin firmware
- After compile marlin firmware, copy "**Robin_nano35.bin**" file to root directory of TF card [from: Marlin -> .pio - > build -> mks_robin_nano35]

- Reset or repower on update firmware