# How to buy
- MKS PWC on Aliexpress  [MKS PWC](https://www.aliexpress.com/item/32853300039.html)

# Video Tutorials
- If display is LCD12864. It can be referred to [LCD12864 PWC](https://www.youtube.com/watch?v=_5F-S-nQG0s)

# Work with MKS TS35
- Wiring:
  
# Use LCD12864
  ## Firmware setting
  - In pins_MKS_ROBIN_NANO_V2.h
  ```
  #define MKSPWC
  #ifdef MKSPWC
    #define SUICIDE_PIN                       PB2   // Enable MKSPWC SUICIDE PIN
    #define SUICIDE_PIN_INVERTING             false // Enable MKSPWC PIN STATE
    #define KILL_PIN                          PA2   // Enable MKSPWC DET PIN
    #define KILL_PIN_STATE                    true  // Enable MKSPWC PIN STATE
  #endif 
  ```

# Use MKS UI with MKS TS35 
  ## Firmware settings
  - In pins_MKS_ROBIN_NANO_V2.h
  ```
  #define MKSPWC
  #ifdef MKSPWC
    #define SUICIDE_PIN                       PB2   // Enable MKSPWC SUICIDE PIN
    #define SUICIDE_PIN_INVERTING             false // Enable MKSPWC PIN STATE
    #define KILL_PIN                          PA2   // Enable MKSPWC DET PIN
    #define KILL_PIN_STATE                    true  // Enable MKSPWC PIN STATE
  #endif 
  ```

  **Note**: You only set it pin and MT_DET_PIN_INVERTING, no need to make other settings

- How to use it
  -  Select Option in the print interface and set the PWC button Manual to Auto




