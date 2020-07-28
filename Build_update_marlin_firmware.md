# Build_firmware
- Download MKS-Robin-Nano-Marlin2.0-Firmware
![1_DOWNLOAD_FIRMWARE](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/1_DOWNLOAD_FIRMWARE.png)

- Set default_envs = mks_robin_nano35_v2 in platformio.ini file
![2_SET_ENVS_PLATFORMIO](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/2_SET_ENVS_PLATFORMIO.png)

- Set SERIAL_PORT and SERIAL_PORT_2 and MOTHERBOARD
![3_4_5_SET_CONFIG](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/3_4_5_SET_CONFIG.png)

- Set TS35 display
![6_SET_TS35](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/6_SET_TS35.png)

- Build firmware
![7_BUILD_FIRMWARE](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/7_BUILD_FIRMWARE.png)

# Update_firmware
- Copy Nano35.bin file to TF card
![8_COPYFILE](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/8_COPYFILE.png)

- Insert TF card to Nano V2.0 board, and repower or reset board
![9_INSERTTF](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/9_INSERTTF.png)

- MKS TS35 display update firmware progress
![10_UPDATING](https://github.com/makerbase-mks/MKS-Robin-Nano-V2/blob/master/hardware/Image-V2/10_UPDATING.png)

# Update Fonts and Images
If you found there was just few blank buttons displayed, it is necessary to update the fonts and images for display. When you download the firmware, there should be fonts and images inside it:https://github.com/makerbase-mks/Mks-Robin-Nano-Marlin2.0-Firmware/tree/master/Firmware, copy the folders of "mks_font" and "mks_pic" to the TF card , insert to the mainboard and reboot , it will update automatically.

# Note
- Thank you for using MKS products. If you have any questions during use, please contact us in time and we will work with you to solve it.
- For more product dynamic information and tutorial materials, you can always follow MKS's Facebook and GitHub and YouTube. Thank you!
![](https://github.com/makerbase-mks/MKS-Robin-Nano/blob/master/hardware/Image/MKS_FGA.png)
