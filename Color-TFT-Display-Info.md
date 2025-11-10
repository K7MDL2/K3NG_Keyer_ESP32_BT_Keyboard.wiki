I have 2 color TFT displays running.  One is a 1.9" ST7789 based color TFT with 320x170 pixels.  The other is a 240x320 capacitive touchscreen, also ST7789 based.  It has fewer available IO pins but is easy to mount. I want to add touch buttons to it.

See this Wiki page for what I purchased: https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/CPU-Module

### 1.9" 170x320 TFT

It is bright and sharp and can get more information on then a standard text 2 or 4 line display.  It has better brightness and contrast as well in a smaller space.

As of Nov 2, 2025 it is available on Amazon for $16 USD.  It has 16MB memory.

https://www.amazon.com/dp/B0D6QXC813

<img width="1067" height="601" alt="image" src="https://github.com/user-attachments/assets/fbfbe2c3-2f3d-4319-b0c7-d70d770066ce" />

<img width="447" height="252" alt="image" src="https://github.com/user-attachments/assets/420518ca-b993-4aff-be38-bb40a0696cc7" />

There is a new #define FEATURE_IDEASPARK_LCD to enable support for it in the config file "keyer_features_and_options_esp32_dev.h"

    //#define FEATURE_LCD_LIQUIDCRYSTAL_I2C   // for K7MDL version on ESP32-WROOM32 using esp-idf, tested on pins 21/22 i2c pins and a 4x20 display
    #define FEATURE_IDEASPARK_LCD             // K7MDL version on ESP32-WROOM with onboard 320x170 color LCD graphics display, uses SPI bus

in the config file "   " the pin assignment are made.

    #elif defined (FEATURE_IDEASPARK_LCD)
      #define bt_keyboard_LED  3  // indicates BT keyboard connection status
      #define paddle_left     25 //32 Needs external 10k Pullup. 32 can be used as touch paddle on ESP32 platform //SP5IOU 20220201
      #define paddle_right    26 //33 Needs external 10k Pullup. 33 can be used as touch paddle on ESP32 platform //SP5IOU 20220201
      #define tx_key_line_1   16  // (high = key down/tx on)
      #define sidetone_line   17 //23         // connect a speaker for sidetone
      #define potentiometer   35 //A3 - VN pin // Speed potentiometer (0 to 3.3V) Use pot from 1k to 10k
      #define ptt_tx_1         5     // PTT ("push to talk") lines
      #define tx_inhibit_pin  13   //9
      #define tx_pause_pin    14  //10

I am using the library TFT_eSPI as an esp-idf component.  I modified the CMakeLists.txt slightly per below.  The project CMakeLists.txt pulls in the component.

   idf_component_register(SRCS "TFT_eSPI.cpp"
                    INCLUDE_DIRS "."
                    PRIV_REQUIRES arduino-esp32)

and also User_Setup.h is modified for the st7789 on the ESP32-WROOM for pin.  I am not sure this file is really being used.  It has a 
KConfig file presenting the config options in esp-idf menuconfig UI.  That is where I made my final changes and I think the values are different than what I see in the User_Setup.h file now.  It took many rounds of trial and error with the setting to get this working right.

        # TFT_eSPI
        #
        CONFIG_TFT_eSPI_ESPIDF=y
        # CONFIG_TFT_ILI9341_DRIVER is not set
        # CONFIG_TFT_ILI9341_2_DRIVER is not set
        # CONFIG_TFT_ST7735_DRIVER is not set
        # CONFIG_TFT_ILI9163_DRIVER is not set
        # CONFIG_TFT_S6D02A1_DRIVER is not set
        # CONFIG_TFT_HX8357D_DRIVER is not set
        # CONFIG_TFT_ILI9481_DRIVER is not set
        # CONFIG_TFT_ILI9486_DRIVER is not set
        # CONFIG_TFT_ILI9488_DRIVER is not set
        # CONFIG_TFT_ST7789_DRIVER is not set
        CONFIG_TFT_ST7789_2_DRIVER=y
        # CONFIG_TFT_R61581_DRIVER is not set
        # CONFIG_TFT_RM68140_DRIVER is not set
        # CONFIG_TFT_ST7796_DRIVER is not set
        # CONFIG_TFT_SSD1351_DRIVER is not set
        # CONFIG_TFT_SSD1963_480_DRIVER is not set
        # CONFIG_TFT_SSD1963_800_DRIVER is not set
        # CONFIG_TFT_SSD1963_800ALT_DRIVER is not set
        # CONFIG_TFT_ILI9225_DRIVER is not set
        # CONFIG_TFT_GC9A01_DRIVER is not set
        CONFIG_TFT_RGB_ORDER=y
        # CONFIG_TFT_BGR_ORDER is not set
        CONFIG_TFT_WIDTH=170
        CONFIG_TFT_HEIGHT=320
        CONFIG_TFT_INVERSION_DISABLE=y
        # CONFIG_TFT_INVERSION_ON is not set
        # CONFIG_TFT_INVERSION_OFF is not set
        CONFIG_TFT_SPI=y
        # CONFIG_TFT_PARALLEL_8_BIT is not set

        #
        # Display SPI config
        #
        CONFIG_TFT_VSPI_PORT=y
        # CONFIG_TFT_HSPI_PORT is not set
        CONFIG_TFT_MISO=19
        CONFIG_TFT_MOSI=23
        CONFIG_TFT_SCLK=18
        CONFIG_TFT_SDA_READ=y
        CONFIG_TFT_SPI_FREQUENCY=27000000
        CONFIG_TFT_SPI_READ_FREQ=20000000
        # end of Display SPI config

        #
        # Control Pin configuration
        #
        CONFIG_TFT_CS=15
        CONFIG_TFT_DC=2
        CONFIG_TFT_RST=4
        CONFIG_ENABLE_BL=y
        CONFIG_TFT_BL=32
        CONFIG_TFT_BACKLIGHT_ON_HIGH=y
        # CONFIG_TFT_BACKLIGHT_ON_LOW is not set
        CONFIG_TFT_BACKLIGHT_ON=1
        # end of Control Pin configuration

        #
        # Fonts
        #
        CONFIG_TFT_LOAD_GLCD=y
        CONFIG_TFT_LOAD_FONT2=y
        CONFIG_TFT_LOAD_FONT4=y
        CONFIG_TFT_LOAD_FONT6=y
        CONFIG_TFT_LOAD_FONT7=y
        CONFIG_TFT_LOAD_FONT8=y
        CONFIG_TFT_LOAD_GFXFF=y
        CONFIG_TFT_SMOOTH_FONT=y
        # end of Fonts

        #
        # Touch screen configuration
        #
        # CONFIG_ENABLE_TOUCH is not set
        # end of Touch screen configuration

        #
        # Other settings
        #
        # CONFIG_DISABLE_WARNINGS is not set
        # end of Other settings
        # end of TFT_eSPI

        #
        # I2C Device Library
        #
        # CONFIG_I2CDEV_USE_LEGACY_DRIVER is not set
        # CONFIG_I2CDEV_AUTO_ENABLE_PULLUPS is not set
        CONFIG_I2CDEV_DEFAULT_SDA_PIN=21
        CONFIG_I2CDEV_DEFAULT_SCL_PIN=22
        CONFIG_I2CDEV_MAX_DEVICES_PER_PORT=8
        CONFIG_I2CDEV_TIMEOUT=1000
        # CONFIG_I2CDEV_NOLOCK is not set
        # end of I2C Device Library


### 3.2" TFT Touchscreen

This is a DIYMalls.  Has 4 corner mounting holes.  Some connectors on the back for i2c and limited IO pins.  It has a Li Battery connection for power and charging which can be handy.

<img width="381" height="549" alt="image" src="https://github.com/user-attachments/assets/fd83ff37-bd2b-428b-ad9b-b60f35a49405" />

<img width="967" height="543" alt="image" src="https://github.com/user-attachments/assets/c55048d0-592c-42d8-a64e-fcddf98a2383" />



