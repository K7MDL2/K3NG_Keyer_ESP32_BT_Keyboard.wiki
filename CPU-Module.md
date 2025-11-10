Updated: Nov 2, 2025 

I have tested with 3 CPU modules, 2 with onboard TFT graphics displays.  They are described below.   




In keyer_features_and_options_esp32_dev.h file you choose the display to match.  I also support the legacy 4x20 "text" LCD display using the PCF8574 I2C port expander.

    //#define FEATURE_LCD_LIQUIDCRYSTAL_I2C   // for K7MDL version on ESP32-WROOM32 using esp-idf, tested on pins 21/22 i2c pins and a 4x20 display
    // *** In Arduino IDE, for these 2 TFT displays, you must edit libraries TFT_eSPI/User_Setup_Select.h to point to the matching User_Setup.h located in main/TFT_e_SPI_Custom_Config 
    // For now it is automatically selected, until the TFT_eSPI library is ever updated overwriting the changes in teh USer_Setup_Seleect.h file.
    #define FEATURE_IDEASPARK_LCD             // K7MDL version on ESP32-WROOM with onboard 1.9" 320x170 color LCD graphics display, uses SPI bus
    //#define FEATURE_TFT7789_3_2inch_240x320_LCD   // K7MDL version on ESP32-WROOM with onboard 3.2" DIYMalls ST7789 240x320 color LCD graphics display, uses SPI bus



**********************************

The CPU module is the ESP32-WROOM-32 dual core module.  It can run off USB power or use an external power supply.  

Chip is ESP32-D0WD-V3 (revision v3.1) Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None Crystal is 40MHz

I am using this dev baseboard and CPU triple pack for $20 on Amazon.  

[ESP32-WROOM-32](https://www.amazon.com/dp/B0C5MJ6CPL)

<img width="1368" height="787" alt="image" src="https://github.com/user-attachments/assets/1eb15240-f0ed-4f7a-974d-e339b7ab1b55" />

**********************************

This one has an onboard 1.9" ST7789 based TFT display, 170x320.  Very bright, sharp, many IO pins.

https://www.amazon.com/ESP32-Development-1-9-inch-LCD/dp/B0D6QXC813

<img width="1500" height="1032" alt="image" src="https://github.com/user-attachments/assets/2f5bf09f-8d6c-4403-86fe-1751e86e7965" />


**********************************

This one is a 3.2" capacitive touchscreen, 240x320.   Not as bright as the 1.9" but still good.  I have not tried the touch capability yet.  It is also ST7789 based. 

https://www.amazon.com/dp/B0CLGDHS16

<img width="980" height="655" alt="image" src="https://github.com/user-attachments/assets/3129fb19-bd0a-45e2-b737-a465e10a6b1b" />


