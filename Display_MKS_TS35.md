# How to buy
  - MKS TS35 on Aliexpress [MKS TS35](https://fr.aliexpress.com/item/1005001446396197.html)

# Motherboard connect
  - MKS TS35 connect to MKS Robin Nano V2 motherboard by EXP1,EXP2

# Marlin firmware setting
  - MKS UI
    - If you download [Mks-Robin-Nano-Marlin2.0-Firmware](https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware)

      - You needn't change it and MKS has config is OK, compile firmware


    - If you download [marlin2.0.6](https://codeload.github.com/MarlinFirmware/Marlin/zip/2.0.6)

      - Configuration.h file : enable **#define TFT_LVGL_UI_SPI**


  - 128x64 Marlin UI
    - Configuration.h file : enable **#define FSMC_GRAPHICAL_TFT**

    - Configuration.h file : enable **#define TOUCH_SCREEN**


  - Color Marlin UI
    - Configuration.h file : enable **#define TFT_480x320_SPI**

    - Configuration.h file : enable **#define TOUCH_SCREEN**

