### Select Display Model to Compile with

To compile for one (or none) of the supported LCD displays, uncomment the appropriate model type in 

    keyer_features_and_options_esp32_dev.h.

You simply uncomment the chosen display model. The rest of the code uses your selection to enable correct the feature and forms the subfolder name under precompiled_images to keep each model's files separate. 

    //#define DISPLAY_TYPE NO_DISPLAY
    //#define DISPLAY_TYPE TEXT_I2C_4x20_LCD
    //#define DISPLAY_TYPE TFT_1_9_IDEASPARK_LCD   // 170x320
    #define DISPLAY_TYPE TFT_3_2_DIYMALLS_LCD  // 240x320
    //#define DISPLAY_TYPE M5STACK_CORE2_LCD
    //#define DISPLAY_TYPE TFT_HOSYOND_320x480_LCD  // 320x480 
    //#define DISPLAY_TYPE TFT_320x480_CAP_LCD  // Sparkle or DIYMalls 3.5" ST7796 320x480 with GT911 capacitive touch

_____________________________________________

### Find and Use the Precompiled firmware files

Once you have compiled with a chosen display (if any), your IDE should upload to your target CPU for you.  If you prefer to skip using the IDE and compiling this project, you can download precompiled images and flash them to your CPU manually.  Find the files per below.

I have automated creation of compiled program files for each display model supported.  The display model name forms the subfolder name where that model's bin files are collected.

Currently you will see subfolders for the display types I currently support.  Their names are self-explanatory.

    /precompiled_images/TFT_3_2_DIYMALLS_LCD
    /precompiled_images/TFT_1_9_IDEASPARK_LCD
    /precompiled_images/TEXT_I2C_4x20_LCD
    /precompiled_images/TFT_HOSYOND_320x480_LCD
    /precompiled_images/TFT_320x480_CAP_LCD

Inside each subfolder you will find 3 bin files, they are the same 3 filenames in each folder.

    K3NG_Keyer.bin
    bootloader.bin
    partition-table.bin

Load these and the associated partition-table and bootloader bin files per the instructions on other Wiki pages here.

https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Using-the-Flash-Download-Tool

https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Flash-Firmware-Using-the-esptool-Utility