### Select Display Model to Compile with

To compile for one (or none) of the supported LCD displays, uncomment the appropriate model type in keyer_features_and_options_esp32_dev.h.

As of Nov 10, 2025 this is copy of the relevant settings for FYI.   You simply uncomment the chosen display model. The rest of the code uses your selection to enable correct the feature and supply a name to append to the compiled binary files.   I will likely change this to generic names in folders named after the model later.  That way the instructions for the firmware download tools remain more generic.

    // These are for build automation.  Precompiled files will be renamed for each display type at each build.
    #define TEXT_I2C_4x20_LCD      1
    #define TFT_1_9_IDEASPARK_LCD  2
    #define TFT_3_2_DIYMALLS_LCD   3

    // Choose one of the display types by uncommenting it
    //#define DISPLAY_TYPE TEXT_I2C_4x20_LCD
    //#define DISPLAY_TYPE TFT_1_9_IDEASPARK_LCD
    #define DISPLAY_TYPE TFT_3_2_DIYMALLS_LCD

    // *** In Arduino IDE, for these 2 TFT displays, you must edit libraries TFT_eSPI/User_Setup_Select.h to point to the matching User_Setup.h located in main/TFT_e_SPI_Custom_Config 
    // For now it is automatically selected, until the TFT_eSPI library is ever updated overwriting the changes in teh USer_Setup_Seleect.h file.
    #if (DISPLAY_TYPE == TEXT_I2C_4x20_LCD)
        #define FEATURE_LCD_LIQUIDCRYSTAL_I2C            // for K7MDL version on ESP32-WROOM32 using esp-idf, tested on pins 21/22 i2c pins and a 4x20 display
    #endif
    #if (DISPLAY_TYPE == TFT_1_9_IDEASPARK_LCD)
        #define FEATURE_IDEASPARK_LCD                   // K7MDL version on ESP32-WROOM with onboard 1.9" 320x170 color LCD graphics display, uses SPI bus  
    #endif
    #if (DISPLAY_TYPE == TFT_3_2_DIYMALLS_LCD)
        #define FEATURE_TFT7789_3_2inch_240x320_LCD     // K7MDL version on ESP32-WROOM with onboard 3.2" DIYMalls ST7789 240x320 color LCD graphics display, uses SPI bus     
    #endif


_____________________________________________

### Find and Use the bin files

As of Nov 10, 2025 I have automated creation of compiled program files for each Display model supported.  The Display Model is appended to the program name (K3NG_Keyer) to form a unique name.

Currently you will see 3 program .bin files, for the 3 types I currently support.  They are self explanatory.  I am assuming the bootloader and partition table are the same for each, at least until they are not.  When that happens I will figure out how to copy and rename them also.  Maybe switch to unique folder names, allowing the same generic .bin file names.  TBD.

    /precompiled_images/
    K3NG_Keyer_TFT_3_2_DIYMALLS_LCD.bin
    K3NG_Keyer_TFT_1_9_IDEASPARK_LCD.bin
    K3NG_Keyer_TEXT_I2C_4x20_LCD.bin
    bootloader.bin
    partition-table.bin

Load these and he associated partition-table and bootloader bin files per the instructions on other Wiki pages here.
https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Using-the-Flash-Download-Tool
https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Flash-Firmware-Using-the-esptool-Utility