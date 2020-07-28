# Motherboard connect
- LCD screen connect nano v2.0 motherboard by EXP1,EXP2
- LCD screen include LCD12864, LCD2004, MKS MINI12864 and so on

# Marlin firmware setting
- Nano V2.0 motherboard general setting
  - Set default_envs = mks_robin_nano35_v2 in platformio.ini file
  - Set #define SERIAL_PORT -1 in Configuration.h file
  - Set #define SERIAL_PORT_2 3 in Configuration.h file and it use to connect to host
- LCD12864 screen
  - Enable #define REPRAP_DISCOUNT_FULL_GRAPHIC_SMART_CONTROLLER in Configuration.h file
- LCD2004 screen
  - Enable #define REPRAP_DISCOUNT_SMART_CONTROLLER in Configuration.h file
- MKS MINI12864 screen
  - Enable #define MKS_MINI_12864 in Configuration.h file