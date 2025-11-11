As of Nov 10, 2025 I have automated creation of compiled program files for each Display model supported.  The Display Model is appended to the program name (K3NG_Keyer) to form a unique name.

Currently you will see 3 program .bin files, for the 3 types I currently support.  They are self explanatory.  I am assuming the bootloader and partition table are the same for each, at least until they are not.  When that happens I will figure out how to copy and rename them also.  Maybe switch to unique folder names, allowing the same generic .bin file names.  TBD.

    /precompiled_images/
    K3NG_Keyer_TFT_3_2_DIYMALLS_LCD.bin
    K3NG_Keyer_TFT_1_9_IDEASPARK_LCD.bin
    K3NG_Keyer_TEXT_I2C_4x20_LCD.bin

Load these and he associated partition-table and bootloader bin files per the instructions on other Wiki pages here.
https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Using-the-Flash-Download-Tool
https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Flash-Firmware-Using-the-esptool-Utility