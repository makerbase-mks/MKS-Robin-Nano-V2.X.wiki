# How to buy
- MKS Robin WIFI on Aliexpress  [MKS Robin WIFI](https://www.aliexpress.com/item/32816882694.html)

# Marlin firmware

- You need download MKS path latest firmware: https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware , ofical marlin have not this wifi function temporarily, We will submit this feature to marlin.

  - Enable Robin Wifi

    - tft_lvgl_configuration.h : #define USE_WIFI_FUNCTION 1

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

  