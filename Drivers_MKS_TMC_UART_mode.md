# Board jumper set
- Use a jumper cap to short the SPI / UART side and the third pin. You can also check the silkscreen on the back of the motherboard about the Mode jumper settings
- Need to use UART mode axis, use jumper cap to connect accordingly
- We use TMC2209 Uart mode for X Y Z E0 E1 axis, follows：
(MKS TMC2209, MKS TMC2208, MKS TMC225 plug in to use UART mode directly, the driver module does not need flying wires)
![MKS_Robin_Nano_V2_UART](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/MKS_Robin_Nano_V2_UART.png)

# Marlin firmware setting
- Nano V2 general settings, you can refer to [here](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/wiki/MKS-Robin-Nano-V2.0-build-and-update-firmware)
- Set X Y Z E0 E1 axis driver type is: TMC2209(If you use TMC2208, you need set driver type as TMC2208) in configuration.h file.
![MKS_Robin_Nano_V2_UART_2209](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/MKS_Robin_Nano_V2_UART_2209.png)

- Set drive current in configuration_adv.h file.
![MKS_Robin_Nano_V2_UART_2209_CURRENT](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/MKS_Robin_Nano_V2_UART_2209_CURRENT.png)

- We build firmware and update it to Nano V2 board.

# TS35 screen set drive current online test
- MKS TS35 screen set current and set stealthChop mode online
![MKS_Robin_Nano_V2_UART_2209_SETCURRENT](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/MKS_Robin_Nano_V2_UART_2209_SETCURRENT.png)
![MKS_Robin_Nano_V2_UART_2209_SETMODE](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/MKS_Robin_Nano_V2_UART_2209_SETMODE.png)

- Connect pronterface test
![MKS_Robin_Nano_V2_UART_2209_TESTOK](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/MKS_Robin_Nano_V2_UART_2209_TESTOK.png)

# Note
- Board power support DC12-24V input,please make sure that the positive and negative poles of the power supply are correct before powering on. otherwise,  the motherboard may be damaged easily.
- Thank you for using MKS products. If you have any questions during use, please contact us in time and we will work with you to solve it.
- For more product dynamic information and tutorial materials, you can always follow MKS's Facebook and GitHub and YouTube. Thank you!
![](https://github.com/makerbase-mks/MKS-Robin-Nano/blob/master/hardware/Image/MKS_FGA.png)