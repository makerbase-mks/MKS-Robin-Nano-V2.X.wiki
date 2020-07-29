# Hardware connection
- 3D TOUCH or BLTOUCH connect to motherboard BLTOUCH interface, you need to pay attention to the 5V, GND S signal sequence

# Marlin config
- In configuration.h file
  - Set Probe Type is BLTOUCH
  ```
    /**
       * The BLTouch probe uses a Hall effect sensor and emulates a servo.
    */
    #define BLTOUCH
  ```
  - Set Bed Leveling is AUTO_BED_LEVELING_BILINEAR
  ```
    //#define AUTO_BED_LEVELING_3POINT
    //#define AUTO_BED_LEVELING_LINEAR
    #define AUTO_BED_LEVELING_BILINEAR
    //#define AUTO_BED_LEVELING_UBL
    //#define MESH_BED_LEVELING
  ```
  - Set Number of servos
  ```
    #define NUM_SERVOS 1 // Servo index starts with 0 for M280 command
  ```
  - Enable  EEPROM_SETTINGS or save eeprom data
  ```
    #define EEPROM_SETTINGS     // Persistent storage with M500 and M501
    //#define DISABLE_M503        // Saves ~2700 bytes of PROGMEM. Disable for release!
    #define EEPROM_CHITCHAT       // Give feedback on EEPROM commands. Disable to save PROGMEM.
    #define EEPROM_BOOT_SILENT    // Keep M503 quiet and only give errors during first load
    #if ENABLED(EEPROM_SETTINGS)
      #define EEPROM_AUTO_INIT  // Init EEPROM automatically on any errors.
    #endif
  ```
  - Set **#define Z_MIN_PROBE_ENDSTOP_INVERTING false**
  - Set **#define Z_MIN_PROBE_PIN PC4**  use Z-MAX
  - Set **#define NOZZLE_TO_PROBE_OFFSET { 10, 10, 0 }** 
  - Set **#define MIN_PROBE_EDGE 10**
- In configuration_adv.h file
  - Enable it
    ```
        #define MIN_PROBE_EDGE_LEFT MIN_PROBE_EDGE
        #define MIN_PROBE_EDGE_RIGHT MIN_PROBE_EDGE
        #define MIN_PROBE_EDGE_FRONT MIN_PROBE_EDGE
        #define MIN_PROBE_EDGE_BACK MIN_PROBE_EDGE
    ```
  - Set the number of grid points per dimension. 
    ```
        // Set the number of grid points per dimension.
        #define GRID_MAX_POINTS_X 3
        #define GRID_MAX_POINTS_Y GRID_MAX_POINTS_X
    ```
  - In src -> gcode -> calibrate -> G28.cpp add set_bed_leveling_enabled(true) last
  
- In pins_MKS_ROBIN_NANO_V2.h file
  - Set #define SERVO0_PIN  PA8

  
