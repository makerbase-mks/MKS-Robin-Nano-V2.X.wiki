# Motherboard connect
- LCD screen connect nano v2.0 motherboard by EXP1,EXP2
- LCD screen include MKS TS35, LCD12864, LCD2004, MKS MINI12864 and so on

# Marlin firmware setting
- Nano V2.0 motherboard general setting
  - Set default_envs = mks_robin_nano35_v2 in platformio.ini file
  - Set #define SERIAL_PORT -1 in Configuration.h file
  - Set #define SERIAL_PORT_2 3 in Configuration.h file and it use to connect to host
- MKS TS35 screen
  - If you download https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware marlin firmware, you need setting it for TS35 screen in configuration.h file
    - Enable TFT_LITTLE_VGL_UI and SPI_GRAPHICAL_TFT
  - If you download [marlin2.0.6](https://codeload.github.com/MarlinFirmware/Marlin/zip/2.0.6) you need setting it for TS35 screen in configuration.h
    - Enable TFT_LVGL_UI_SPI