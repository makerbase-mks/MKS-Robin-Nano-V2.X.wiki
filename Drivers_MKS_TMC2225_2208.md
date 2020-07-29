MKS TMC2208 and MKS TMC2225 are used in exactly the same way.The only difference between TMC2225 and TMC2208 is package.The package of TMC2225 is HTSSOP,and the package of TMC2208 is QFN, so TMC2225 have better heat dissipation performance.

# How to buy
- MKS TMC2225 on Aliexpress  [MKS TMC2225](https://www.aliexpress.com/item/4001149124672.html)
- MKS TMC2208 on Aliexpress  [MKS TMC2208](https://www.aliexpress.com/item/32888980385.html)

# Dir/step mode setting
- TMC2208 TMC2225 MICROSTEP
  ```
          MKS TMC2208                      MKS TMC2225
  MS1 | MS2 | Microstep Setting    MS1 | MS2 | Microstep Setting
  GND | GND | 8 microsteps         GND | GND | 4 microsteps
  VCC | GND | 2 microsteps         VCC | GND | 8 microsteps
  GND | VCC | 4 microsteps         GND | VCC | 16 microsteps
  VCC | VCC | 16 microsteps        VCC | VCC | 32 microsteps
  GND = Jumpers open               VCC = Jumpeers connection
  MS1 = motherboard M0             MS2 = motherboard M1
  ```
- Driver current regulation
  - Verf measures the voltage of Gnd and potentiometer middle
  - Please DO NOT connect the motors when measuring the voltage, or it's easy to burn the drive
  - Please connect the power supply when measuring voltage as well, do not connect only the USB power
  - **I=Vref**    Default I=**1.25A**

# Uart mode set(take X axis as example)
- Use a jumper cap to short the SPI / UART side and the third pin. You can also check the silkscreen on the back of the motherboard about the Mode jumper settings
```
  TMC UART moder set
     O O O  M0
     O O O  M1
     O=O O  M2
     O O 
  MKS TMC2209, MKS TMC2208, MKS TMC225 plug in to use UART mode directly, the driver module does not need flying wires
```

- Marlin firmware setting
  - Nano V2.0 motherboard general setting
    - Set default_envs = mks_robin_nano35_v2 in platformio.ini file
    - Set **#define SERIAL_PORT -1** in Configuration.h file
    - Set **#define SERIAL_PORT_2 3** in Configuration.h file and it use to connect to host
    - Enable **MKS TS35** display screen
      - If you download mks path nano firmware, you need enable **#define TFT_LITTLE_VGL_UI** and **#define SPI_GRAPHICAL_TFT**
      - If you download marlin2.0.6 firmware, you only need enable **#define TFT_LVGL_UI_SPI**
    - Enable **#define EEPROM_SETTINGS** in configuration.h for save eeprom data
  - Enable uart mode
    -  Configuration.h: **#define X_DRIVER_TYPE  TMC2208** (TMC2225 and TMC2208 setting method is the same)
  - Set current and microsteps
    -  Configuration_adv.h: **#define X_CURRENT       800**  (Set current to 800*1.414 ma,peak current=Value*1.414)
    -  Configuration_adv.h: **#define X_MICROSTEPS    16**  (Set MICROSTEPS, 16 recommended)
  - Enable low-speed Stealthchop,high-speed Spreadcycle
    -  Configuration_adv.h: **#define HYBRID_THRESHOLD**            (enable HYBRID_THRESHOLD)
    -  Configuration_adv.h: **#define X_HYBRID_THRESHOLD     100**  (Set the speed of mode conversion)
  - Build and update firmware to motherboard
  
- Uart mode test
  - You can send to the board  M122 test uart mode is ok or not(need enable **#define TMC_DEBUG** in configuration_adv.h file). If not ok,you will get nothing, if ok, you will get info like this: 
  ```
    		X	Y	Z	E
Address		0	0	0	0
Enabled		false	true	false	false
Set current	600	800	800	800
RMS current	581	795	795	795
MAX current	819	1121	1121	1121
Run current	18/31	25/31	25/31	25/31
Hold current	9/31	12/31	12/31	12/31
CS actual	9/31	12/31	12/31	12/31
PWM scale	11	14	14	14
vsense		1=.18	1=.18	1=.18	1=.18
stealthChop	false	true	true	true
msteps		16	16	16	16
tstep		max	max	max	max
PWM thresh.
[mm/s]
OT prewarn	false	false	false	false
off time	3	3	3	3
blank time	24	24	24	24
hysteresis
 -end		-1	-1	-1	-1
 -start		1	1	1	1
Stallguard thrs	0	0	0	0
DRVSTATUS	X	Y	Z	E
sg_result	0	0	0	0
stst
olb		*
ola		*
s2gb
s2ga
otpw
ot
157C
150C
143C
120C
s2vsa
s2vsb
Driver registers:
		X	0x80:09:00:C0
		Y	0xC0:0C:00:00
		Z	0xC0:0C:00:00
		E	0xC0:0C:00:00
Testing X connection... OK
Testing Y connection... OK
Testing Z connection... OK
Testing E connection... OK
  ```
  - MKS TS35 screen check it
    - **Settings** -> **Config** -> **Motor settings** -> **TMC Current settings**

- Change parameter and save
  - By MKS TS35
    - Change and save parameter: **Settings** -> **Config** -> **Motor settings** -> **TMC Current settings** or ** TMC Step mode settings**

  - By LCD12864: 
    - Change parameter: **Configuration** -> **Advanced Settings** -> **TMC Drivers** 
    - Save parameter: **Configuration** -> **Store Settings**
    - Load parameter: **Configuration** -> **Load Settings**

  - By repetier(Pronterface..):
    - Send M906 setting current, for example, M906 X500 setting x-axis current is 500ma
    - Send M500 save parameter
    - Send M501 load parameter

# Note
- Board power support DC12-24V input,please make sure that the positive and negative poles of the power supply are correct before powering on. otherwise,  the motherboard may be damaged easily.
- Thank you for using MKS products. If you have any questions during use, please contact us in time and we will work with you to solve it.
- For more product dynamic information and tutorial materials, you can always follow MKS's Facebook and GitHub and YouTube. Thank you!
![](https://github.com/makerbase-mks/MKS-Robin-Nano/blob/master/hardware/Image/MKS_FGA.png)