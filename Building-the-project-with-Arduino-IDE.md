You can build this project with Arduino IDE (2.3.7) and it will work on all models I tested with the following limitations:

1. MCP23017 Port Expander will not work until I convert to an Arduino compatible library.  Switch this feature off for each board.

2. There is 1 BT keyboard known to work, the Rii i8+, which has BLE capability.  Some versions appear to have dropped the BT capability. You do not need to pair it each time you boot up to connect which is nice, but it does not reconnect on loss of connection, you have to reboot the CPU.  If you do not need a BT keyboard, you can turn the BT Feature OFF and speed up bootup time.  There is no harm in leaving BT feature turned on (default) even if you do not use a BT keyboard today just takes several seconds at startup while it searches for a BT keyboard.

You will need to copy and edit some library files, procedure is below.

### Understanding the ESP-IDF environment 

I normally use ESP-IDF which gives me complete control, I can alter the source for the libraries easily which helps debugging. I also get fine grained control of debug info.  As of Dec 30, 2025, I am using Visual Studio Code with the ESP-IDF extension and ESP-IDF V5.5.2. I also use Arduino-esp32 library, currently at 3.3.5.  Under ESP-IDF the i8+, K380s and K380 keyboards all work, except the BLE keyboards (K380s and i8+) do not reconnect for some reason.  The K380 is seamless.  Under Arduino on the i8+ works as mentioned above.

In ESP-IDF non-Espressif hosted libraries are included the 'component' folders which are included in this repo and is parallel to the 'main' folder.  
The library (aka component) TFT_eSPI is from my fork at https://github.com/K7MDL2/TFT_eSPI which has minor changes mostly around the User_Setup related files.

I also use these external libraries.  More info below
    TFT_eSPI
    LiquidCrystal_I2C 1.5.0 by F Malpartida
    TAMC_GT911 ( gt911-arduino in the Arduino libraries folder)
    bt_keyboard (renamed to BTKeyboard in the Arduino libraries folder)

The remaining required libraries reside in the esp-idf managed_components folder which are not in this repo.  These are libraries that are hosted by Espressif and when listed in the project file idf_component.yml, they are automatically downloaded during a built or project configuration.  During builds they are version checked and reported.  In ESP-IDF you can use idf.py update_dependencies to update them. Many will appear in your install but the key ones I installed are:

    MCP23017 support is from esp-idf-lib/mcp23x17 managed component v1.1.9.
    PCF8574 support is from esp-idf-lib_pcf8574 managed component v1.0.8.
    4x20 LCD support is from panigrah_esp32-idf-hd44780 v 0.0.3
    espressif_arduino-esp32 - The Arduino IDE will use the board support package and provide this library.

When you run an esp-idf build on the command line or in VS Code, these libraries are populated if missing.   

**Given that I have a working ESP-IDF to start with I am not sure yet what happens on a clean system with only Arduino IDE trying to build on this repository.**   I just rename main/main.cpp to main/main.ino and make some other small changes and then compile and it works.  How much work it takes to get the missing libraries installed on clean install is unknown to me yet.

### Using Arduino IDE

1. Clone this repo to your computer.  Having already built this under ESP-IDF, I convert to Arduino doing these steps:

2. Install the needed libraries by copying them from this repo's 'components' folder to your Arduino\libraries folder.  You will see these external libraries (among others) reported at the end of a successful compile.  Some are only loaded when needed such as the GT911 for the 3.2" and HD44780 for the Text LCD.   As of Dec 30, I do not have the MCP23017 port expander set up for Arduino.  I am using an esp32 managed component and have to switch to a generic library, which there are several to choose amongst.

`

     Using library BTKeyboard at version 0.1 in folder: D:\Documents\Arduino\libraries\BTKeyboard
     Using library TFT_eSPI at version 2.5.43 in folder: D:\Documents\Arduino\libraries\TFT_eSPI
     Using library TAMC_GT911 at version 1.0.2 in folder: D:\Documents\Arduino\libraries\gt911-arduino 
     Using library LiquidCrystal I2C at version 1.1.2 in folder: D:\Documents\Arduino\libraries\LiquidCrystal_I2C 
`

TAMC_GT911 (installs as gt911-arduino in the libraries folder) used for the DIYMALLS 3.2" capacitive touchscreen model. It uses a I2C GT911 touch controller.   The 3.5" Hoysond uses a XPT2046 touch controller and shares the SPI bus with the display.  TFT_eSPI has built in support for this.

3. Rename main\main.cpp to main\main.ino
4. Install TAMC_GT911 (from Arduino library manager or copy it from components\gt911-arduino)  - note the folder name change
5. Copy components\LiquidCrystal_I2C to Arduino libraries folder LiquidCrystal_I2C 
6. Copy components\bt_keyboard folder to Arduino libraries folder BTKeyboard  - note the folder name change
6a. Copy the BTKeyboard\src files up one level to \BTKeyboard folder.  You can delete src or not.
7. Copy components\TFT_eSPI folder to Arduino libraries folder TFT_eSPI
8. Copy components\TFT_e_SPI_Custom_Config files (not the folder) into libraries\TFT_eSPI\User_Setups folder
9. Modify libraries\TFT_eSPI\User_Setup_Select.h file to use new paths to your User_Setups\Userxxx.h files.  For example, change the #include lines for each display type to look like this:  #include <User_Setups\User_Setup_IdeaSpark_170x320.h>.  The text below shows what the final result looks like.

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
10. Open Arduino IDE

11. In File->Preferences->Settings edit the 'Additional boards manger URLs:' field to add these to what may already exist.  A comma separates each URL.

    https://dl.espressif.com/dl/package_esp32_index.json
    https://espressif.github.io/arduino-esp32/package_esp32_index.json
    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

12. Install esp32 by Espressif System board package.  I tested with 3.3.4.  3.3.5 failed to install for me.  It worked on a clean system.

13. In the Arduino IDE Tools menu I use these settings for all boards.  The 1.9" is actually a 16MB board, the rest are 4MB.  Note the partion Type is set to 'Huge APP'.

<img width="366" height="504" alt="image" src="https://github.com/user-attachments/assets/5d9159d3-af2e-415b-bc31-7f3a84722e04" />

14. Compile and run.  Assuming BT is enabled (default) you will see a startup screen on the display and on the serial terminal y will see it list discovered BT and BLE devices.  If it finds none, it says so then begins normal keyer operation.  You can use the serial terminal to see status, do code practice training, configure things, program memories, play memories, send CW, or use the straight key if enabled, and the paddles if connected.  Some uses only use a keyboard or their logging program keyer support.

<img width="1190" height="412" alt="image" src="https://github.com/user-attachments/assets/540cebeb-9910-457f-a4e4-88b9895a5266" />

