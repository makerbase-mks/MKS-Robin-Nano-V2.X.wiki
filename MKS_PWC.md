# How to buy
- MKS PWC on Aliexpress  [MKS PWC](https://www.aliexpress.com/item/32853300039.html)

# Video Tutorials
- If display is LCD12864. It can be referred to [LCD12864 PWC](https://www.youtube.com/watch?v=_5F-S-nQG0s)

# Work with MKS TS35
- Wiring:
  

- Firmware setting
  -  Configuration.h：
  ```
  // Enable Power Supply Control
  #define PSU_CONTROL
  #define PSU_ACTIVE_HIGH true
  ```
  -  pins_MKS_ROBIN_NANO_V2.h file setting
  ```
  #define PS_ON_PIN                      PB2   // PW_OFF
  #define KILL_PIN 			 PA2   // PW_DET
  #define KILL_PIN_INVERTING 		 true  // 
  ```

- How to use it
  -  Select Option in the print interface and set the PWC button Manual to Auto




