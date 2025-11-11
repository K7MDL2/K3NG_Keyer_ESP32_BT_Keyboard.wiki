### Select Display Model to Compile with

To compile for one (or none) of the supported LCD displays, uncomment the appropriate model type in keyer_features_and_options_esp32_dev.h.

You simply uncomment the chosen display model. The rest of the code uses your selection to enable correct the feature and forms the subfolder name under precompiled_images to keep each model's files separate. 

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

Once you have compiled with a chosen display (if any), your IDE should upload to your target CPU for you.  If you want to find the compiled .bin files, or want to flash them manually, find the files per below.

As of Nov 10, 2025 I have automated creation of compiled program files for each display model supported.  The display model name forms the subfolder name where that model's bin files are collected.

Currently you will see 3 subfolders for the 3 display types I currently support.  Their names are self-explanatory.

    /precompiled_images/TFT_3_2_DIYMALLS_LCD
    /precompiled_images/TFT_1_9_IDEASPARK_LCD
    /precompiled_images/TEXT_I2C_4x20_LCD

Inside each subfolder you will find 3 bin files, they are the same 3 filenames in each folder.

    K3NG_Keyer.bin
    bootloader.bin
    partition-table.bin

Load these and the associated partition-table and bootloader bin files per the instructions on other Wiki pages here.

https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Using-the-Flash-Download-Tool

https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Flash-Firmware-Using-the-esptool-Utility