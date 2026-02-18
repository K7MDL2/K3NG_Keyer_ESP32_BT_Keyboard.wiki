I have these color TFT displays running.  

For ESP32
1. 1.9" ST7789 based color TFT with 320x170 pixels.  
2. 3.2" 240x320 capacitive touchscreen, also ST7789 based. GT911 i2c touch controller. It has fewer available IO pins but is easy to mount to a front panel. Has room for 1 row of touch buttons.
3. 3.5" 320x480 resistive touchscreen, ST7796, XPT2046 touch controller. A few more IO ports.  With the higher res, get more char per line and a larger status bar, larger fonts and larger touch buttons.
4. 3.5" 320x480 capacitive touchscreen, ST7796, GT911 i2c touch controller.

For Pico
1. 3.5" 320x480 resistive touchscreen, ILI8488. XPT2046 touch controller. Pico2W board plugs into the back.  Suggest getting a module without header pins installed and install pin header with long pins on both sides so you can attach peripherals.

More info about each on this Wiki page https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/CPU-Module

Because the larger displays have limited IO pins, a port expansion board may be required.  I have FEATURE_MCP23017_EXPANDER to shift the paddle and straight key pins to the expander Port A pins 0-2.  The other pins will be mostly outputs.  The speaker connector is used for the buzzer.

FEATURE_TOUCH_DISPLAY draws buttons under the CW text scroll area and pops up windows on the larger touch displays.  You can select a single panel of 16 smaller buttons, or 1 to 4 rows of 4 larger buttons.

Below is the 3.2" TFT with Touch buttons enabled.  Pressing button 1 pops up a blue window overlaying the CW text area for info like compass and showing CW memory contents, data entry, and info purposes.  To the left is an I2C connected 16 port expander (MCP23017). CW paddles are on pins PA0 and PA1. Straight key is on pin PA2.

![20251218_140554](https://github.com/user-attachments/assets/d479149d-1c90-4bd2-a0f3-65c7fef7690f)


In the file keyer_features_and_options_esp32_dev.h you can select which display you like.  The old school 4x20 with i2c, or one of the TFT displays.

For ESP32
````
//#define DISPLAY_TYPE NO_DISPLAY
//#define DISPLAY_TYPE TEXT_I2C_4x20_LCD
//#define DISPLAY_TYPE TFT_1_9_IDEASPARK_LCD   // 170x320
#define DISPLAY_TYPE TFT_3_2_DIYMALLS_LCD  // 240x320
//#define DISPLAY_TYPE M5STACK_CORE2_LCD
//#define DISPLAY_TYPE TFT_HOSYOND_320x480_LCD  // 320x480 
````
For Pico 
````
//#define DISPLAY_TYPE NO_DISPLAY
#define DISPLAY_TYPE TFT_PICO_320x480_RES_LCD  // 3.5" 320x480 Waveshare with XPT2046 resistive Touch controller, IL:9488 display, usng TFT_eSPI lib
````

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

The group of setting below represent most of the touch related settings possible for each display.  Some are hardware dependent like the USE_RES_TOUCH (XPT2046) and USE_GT911_BUTTONS.   TASK items will run that feature in a standalone FreeRTOS task in parallel with the main program.  Not all tasks will run on all display types properly.

````
#define FEATURE_TOUCH_DISPLAY     // enables touch features
//#define TOUCH_BUTTON_16                // single panel of 16 buttons, only on 320x480 or larger displays.  1-4 rows of 4 buttons default.
#define BUTTON_ROWS 2                          // 1-4 rows allowed. Ignored if TOUCH_BUTTON_16 enabled. Must have FEATURE_TOUCH_DISPLAY enabled.
#define TFT_320_480                                    // sets screen layout appropriate for this resolution.  Undefined it is 240x320/170x320
#define USE_RES_TOUCH                         // For XPT2046 resistive Touch Controller
//#define TOUCH_GT911_BUTTONS    // use GT911 touch controller for buttons
//#define USE_TOUCH_TASK                    // run check_touch_buttons event handler in a task – warning - does not work on all display types well.
#define SET_CAL                                            // apply cal parameters set in keyer_pin_settings_esp32_dev.h file
//#define CAL_TOUCH                                // uncomment only for calibrating the display at startup, then comment out to run normal program.
````
