I have these color TFT displays running.  
1. 1.9" ST7789 based color TFT with 320x170 pixels.  
2. 3.2" 240x320 capacitive touchscreen, also ST7789 based.  It has fewer available IO pins but is easy to mount. Has room for touch buttons. 
3. 3.5" 320x480 resistive touchscreen, ST7796. A few more IO ports.  With the higher res, get more char per line and a larger status bar.

More info about each on this Wiki page https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/CPU-Module

Because the larger displays have limited IO pins, a port expansion board is required.  I have FEATURE_MCP23017_EXPANDER to shift the paddle and straight key pins to the expander Port A pins 0-2.  The other pins will be mostly outputs.  The speaker connector is used for the buzzer.

FEATURE_TOUCH_DISPLAY draws buttons under the CW text scroll area and pops up windows on the larger touch displays.  

Below is the 3.2" TFT with Touch buttons enabled.  Pressing button 1 pops up a blue window overlaying the CW text area for future menu, data entry, and info purposes.  To the left is an I2C connected 16 port expander (MCP23017).  CW paddles are on pins PA0 and PA1. Straight key is on pin PA2.

<img width="1137" height="562" alt="image" src="https://github.com/user-attachments/assets/56edd2a0-9e8e-417b-a653-11c4d5234b7c" />

In the file keyer_features_and_options_esp32_dev.h you can select which display you like.  The old school 4x20 with i2c, or one of the TFT displays.

    //#define DISPLAY_TYPE NO_DISPLAY
    //#define DISPLAY_TYPE TEXT_I2C_4x20_LCD
    //#define DISPLAY_TYPE TFT_1_9_IDEASPARK_LCD   // 170x320
    #define DISPLAY_TYPE TFT_3_2_DIYMALLS_LCD  // 240x320
    //#define DISPLAY_TYPE M5STACK_CORE2_LCD
    //#define DISPLAY_TYPE TFT_HOSYOND_320x480_LCD  // 320x480 

### 1.9" 170x320 TFT

It is bright and sharp and can get more information on then a standard text 2 or 4 line display.  It has better brightness and contrast as well in a smaller space.

As of Nov 2, 2025 it is available on Amazon for $16 USD.  It has 16MB memory.

https://www.amazon.com/dp/B0D6QXC813

<img width="1067" height="601" alt="image" src="https://github.com/user-attachments/assets/fbfbe2c3-2f3d-4319-b0c7-d70d770066ce" />

<img width="447" height="252" alt="image" src="https://github.com/user-attachments/assets/420518ca-b993-4aff-be38-bb40a0696cc7" />


I am using the library TFT_eSPI as an esp-idf component.  I modified the CMakeLists.txt slightly per below.  The project CMakeLists.txt pulls in the component.

   idf_component_register(SRCS "TFT_eSPI.cpp"
                    INCLUDE_DIRS "."
                    PRIV_REQUIRES arduino-esp32)

The TFT_eSPI library User_Setup.h file is customized and located in the project directory under components.  For each display it takes a self-describing form like this example:

    components/TFT_e_SPI_Custom_Config/User_Setup_IdeaSpark_170x320.h

The User_Setup.h is modified for the ESP32-WROOM32 correct pins. It has a KConfig file which presents the config options in the esp-idf menuconfig UI.  I renamed KConfig file so it is not used and use the User_Setup.h files only.  

sdkconfig.defaults has some important settings captured for this project. They are applied when you run menuconfig or do a make to produce teh sdkconfig file.
        
Pins must be set that are available and can handle input or output.  
