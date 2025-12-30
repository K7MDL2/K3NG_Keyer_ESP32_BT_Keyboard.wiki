I normally use ESP-IDF which gives me complete control and I can alter the source for the libraries easily which helps debugging. and I get fine grained control of debug info.  As of Dec 30, 2025 I am using Visual Studio Code with the ESP-IDF extension V5.5.2. I also use Arduino-esp32, currently at 3.3.5.   BT and BLE keyboards work with this combination.

In ESP-IDF non-Espressif hosted libraries are including the component folders which are included in this repo.
TFT_eSPI - from my fork at https://github.com/K7MDL2/TFT_eSPI which has minor changes mostly around the User_Setup related files.

    LiquidCrystal_I2C 1.5.0 by F Malpartida.  
    TAMC_GT911 (installs as gt911-arduino in teh libraries folder)
    bt_keyboard

The remaining required libraries reside in the managed_component folder.  These are libraries that are hosted by Espressif and when listed in the project file idf_component.yml, they are automatically downloaded.  During builds they version checked and reported.  You can use idf.py update_dependencies to update them. Many will appear in your install but the key ones I installed are:

    MCP23017 support is from esp-idf-lib/mcp23x17 managed component v1.1.9.
    PCF8574 support is from esp-idf-lib_pcf8574 managed component v1.0.8.
    The 4x20 LCD support is from panigrah_esp32-idf-hd44780 v 0.0.3
    espressif_arduino-esp32

When you run an esp-idf base build on the command line or in VS Code, these libraries are populated if missing.   I am not sure yet what happens on a clean system with only Arduino IDE trying to build on this repository.   I just rename main/main.cpp to main/main.ino and make some other small changes and then compile and it works.  How much work it takes to get the libraries installed on clean install is unknown to me yet.

### Using Arduino IDE

First clone this repo to your computer.  Having built this under ESP-IDF, I convert to Arduino doing these steps:

Install the needed libraries.  Copy them from the components folder to your Arduino\libraries folder.

You will see these external libraries (among others) reported at the end of a successful compile.  Some are only loaded when needed such as the GT911 for the 3.2" and HD44780 for the Text LCD.   As of Dec 30, I do not have the MCP23017 port expander set up for Arduino.  I am using an esp32 managed component and have to switch to a generic library, which there are several to choose amongst.

    Using library BTKeyboard at version 0.1 in folder: D:\Documents\Arduino\libraries\BTKeyboard
    Using library TFT_eSPI at version 2.5.43 in folder: D:\Documents\Arduino\libraries\TFT_eSPI
    Using library TAMC_GT911 at version 1.0.2 in folder: D:\Documents\Arduino\libraries\gt911-arduino 

TAMC_GT911 (installs as gt911-arduino in the libraries folder) used for the DIYMALLS 3.2" capacitive touchscreen model. It uses a I2C GT91 touch controller.   The 3.5" Hoysond used a XPT2046 touch controller and shares the SPI bus with the display.  TFT_eSPI has built in support for this.


1. Rename main\main.cpp to main\main.ino
2. Install TAMC_GT911 (from Arduino library manager or copy it from components\gt911-arduino)
3. Copy components\BTKeyboard folder to Arduino libraries folder BTKeyboard
4. Copy components\TFT_eSPI folder to Arduino libraries folder TFT_eSPI.   
5. Copy components\TFT_e_SPI_Custom_Config files (not the folder) into libraries\TFT_eSPI\User_Setups folder
6. Modify libraries\TFT_eSPI\User_Setup_Select.h file to use new paths to your User_Setups\Userxxx.h files.  For example, change the #include lines for each display type to look like this:  #include <User_Setups\User_Setup_IdeaSpark_170x320.h>

`
    ///////////////////////////////////////////////////////
    //   User configuration selection lines are below    //
    ///////////////////////////////////////////////////////

    // Only ONE line below should be uncommented to define your setup.  Add extra lines and files as needed.
    
    #include "keyer_features_and_options_esp32_dev.h"

    // for K7MDL version on ESP32-WROOM32 using esp-idf, tested on pins 21/22 i2c pins and a 4x20 display
    #if (DISPLAY_TYPE == TFT_1_9_IDEASPARK_LCD || CONFIG_DISPLAY_TYPE == TFT_1_9_IDEASPARK_LCD)
      //#define FEATURE_IDEASPARK_LCD                   // K7MDL version on ESP32-WROOM with onboard 1.9" 320x170 color LCD graphics display, uses SPI bus  
      #include <User_Setups\User_Setup_IdeaSpark_170x320.h>
    #elif (DISPLAY_TYPE == TFT_3_2_DIYMALLS_LCD || CONFIG_DISPLAY_TYPE == TFT_3_2_DIYMALLS_LCD)
      //#define FEATURE_TFT7789_3_2inch_240x320_LCD     // K7MDL version on ESP32-WROOM with onboard 3.2" DIYMalls ST7789 240x320 color LCD graphics     display, uses SPI bus     
        #include <User_Setups\User_Setup_DIYMalls_240x320.h>
    #elif (DISPLAY_TYPE == M5STACK_CORE2_LCD || CONFIG_DISPLAY_TYPE == M5STACK_CORE2_LCD)
        //#define FEATURE_M5STACK_CORE2     // K7MDL version on ESP32-WROOM with onboard 3.2" DIYMalls ST7789 240x320 color LCD graphics display, uses SPI bus     
       #include <User_Setups\User_Setup_M5Stack_Core2.h>
    #elif (DISPLAY_TYPE == TFT_HOSYOND_320x480_LCD || CONFIG_DISPLAY_TYPE == TFT_HOSYOND_320x480_LCD)
       //#define FEATURE_TFT_HOSYOND_320x480_LCD     // K7MDL version on ESP32-WROOM with onboard 3.2" DIYMalls ST7789 240x320 color LCD graphics display,         uses SPI bus     
      #include <User_Setups\User_Setup_Hosyond_320x480.h>
    #else
      #include <User_Setup.h>           // Default setup is root library folder
    #endif
`


