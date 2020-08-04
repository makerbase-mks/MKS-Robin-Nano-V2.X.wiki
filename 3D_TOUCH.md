# Hardware connection
- 3D TOUCH or BLTOUCH connect to motherboard BLTOUCH interface, you need to pay attention to the 5V, GND S signal sequence
- About more information, you can refer to [3D Touch bltouch tutorial](https://www.youtube.com/watch?v=r2A0b7XQEaI)

# How to buy
- 3D Touch on Aliexpress  [3D Touch](https://www.aliexpress.com/item/32890485972.html)

# Video Tutorials
- If display is LCD12864. It can be referred to [LCD12864 3dtouch](https://www.youtube.com/watch?v=r2A0b7XQEaI)

- If display is MKS TFT35. It can be referred to [MKS TFT35 3dtouch](https://www.youtube.com/watch?v=CB1x841_WYo)

# Measure probe to nozzle offset
- Refer to video tutorials for measurement method

- The position of the probe in the coordinate system with the nozzle as the origin

- Z value shall be accurate, and can be adjustment by z-offset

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
  - Set to true to invert the logic of the probe
  ```
    #define Z_MIN_PROBE_ENDSTOP_INVERTING false // Set to true to invert the logic of the probe.
  ```
  - Set Z_MIN_PROBE_PIN
  ```
    /**
    * Z_MIN_PROBE_PIN
    *
    * Define this pin if the probe is not connected to Z_MIN_PIN.
    * If not defined the default pin for the selected MOTHERBOARD
    * will be used. Most of the time the default is what you want.
    *
    *  - The simplest option is to use a free endstop connector.
    *  - Use 5V for powered (usually inductive) sensors.
    *
    *  - RAMPS 1.3/1.4 boards may use the 5V, GND, and Aux4->D32 pin:
    *    - For simple switches connect...
    *      - normally-closed switches to GND and D32.
    *      - normally-open switches to 5V and D32.
    *
    */
    #define Z_MIN_PROBE_PIN PC4  //32 // Pin 32 is the RAMPS default
  ```
  - Set  NOZZLE_TO_PROBE_OFFSET
  ```
    /**
    * Z Probe to nozzle (X,Y) offset, relative to (0, 0).
    *
    * In the following example the X and Y offsets are both positive:
    *
    *   #define NOZZLE_TO_PROBE_OFFSET { 10, 10, 0 }
    *
    *     +-- BACK ---+
    *     |           |
    *   L |    (+) P  | R <-- probe (20,20)
    *   E |           | I
    *   F | (-) N (+) | G <-- nozzle (10,10)
    *   T |           | H
    *     |    (-)    | T
    *     |           |
    *     O-- FRONT --+
    *   (0,0)
    *
    * Specify a Probe position as { X, Y, Z }
    */
    #define NOZZLE_TO_PROBE_OFFSET { 10, 10, 0 }  //
  ```
  - Set MIN_PROBE_EDGE
  ```
    // Most probes should stay away from the edges of the bed, but
    // with NOZZLE_AS_PROBE this can be negative for a wider probing area.
    #define MIN_PROBE_EDGE 10
  ```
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
- In pins_MKS_ROBIN_NANO_V2.h file
  - Set #define SERVO0_PIN  PA8

- In src -> gcode -> calibrate -> G28.cpp add set_bed_leveling_enabled(true) last

# Note
- Board power support DC12-24V input,please make sure that the positive and negative poles of the power supply are correct before powering on. otherwise,  the motherboard may be damaged easily.
- Thank you for using MKS products. If you have any questions during use, please contact us in time and we will work with you to solve it.
- For more product dynamic information and tutorial materials, you can always follow MKS's Facebook and GitHub and YouTube. Thank you!
![](https://github.com/makerbase-mks/MKS-Robin-Nano/blob/master/hardware/Image/MKS_FGA.png)

  
