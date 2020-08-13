# How to buy
- MKS Robin WIFI on Aliexpress  [MKS Robin WIFI](https://www.aliexpress.com/item/32816882694.html)

# Marlin firmware

- You need download MKS path firmware: https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware , ofical marlin have not this wifi function temporarily, We will submit this feature to marlin.

- You just need to settings the following

  - Set default_envs = mks_robin_nano35_v2 in platformio.ini file

  - Set **#define SERIAL_PORT -1** in Configuration.h file

  - Set **#define SERIAL_PORT_2 3** in Configuration.h file and it use to connect to host

  - Enable **#define TFT_LVGL_UI_SPI** in Configuration.h file for MKS TS35 display screen

- Copy **Robin_nano35.bin** file and **asset folder** to TF card, reset or repower on and update firmware

# Motherboard connect
- MKS Robin WIFI connect to MKS Robin Nnao V2 by WIFI interface

# Connect network
- Tips: **MKS Robin WIFI has uploaded firmware on the factory, so you need't update the firmware again**

- Wi-Fi mode setting
  
  - MKS TS35 display screen: **Settings -> Config -> Adavance settings ->Wi-Fi parameter settings, Wi-Fi Mode select STA**
  
  - Has two ways to connect to WIFI
    - 1. Wi-Fi parameter settings interface: Settings **Wi-Fi Name** and **Wi-Fi Password**, connect directly to the network and you can go to screen **Settings -> WiFi**, check IP address.
  
    - 2. MKS TS35 display screen: **Settings -> WiFi**, Waiting for WIFI to scan nearby networks, connect you want to the network and it will display IP address by MKS TS35 WIFI interface

# Test Wi-Fi
- Connect Wi-Fi IP by Web

- **This firmware version does not currently support file transfer**. We will add the function of transferring gcode file by WIfi In the future

  