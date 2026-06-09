Updated: Feb 18, 2026

I have tested with 5 ESP32-WROOM32 CPU modules, 4 with onboard TFT graphics displays.  They are described below.   The M5Stack Core2 display is not working yet.  

I have also tested with a Pico 2W plugged into a 3.5" TFT module.  

These all work the same with some BT connection behavior differences, and of course, screen size layout changes.

In keyer_features_and_options_esp32_dev.h file you choose the display to match.  I also support the legacy 4x20 "text" LCD display using the PCF8574 I2C port expander.

For ESP32
````
//#define DISPLAY_TYPE NO_DISPLAY  // for headless usage
//#define DISPLAY_TYPE TEXT_I2C_4x20_LCD
//#define DISPLAY_TYPE TFT_1_9_IDEASPARK_LCD   // 170x320
#define DISPLAY_TYPE TFT_3_2_DIYMALLS_LCD  // 240x320
//#define DISPLAY_TYPE M5STACK_CORE2_LCD  // not working yet
//#define DISPLAY_TYPE TFT_HOSYOND_320x480_LCD  // 320x480 
//#define DISPLAY_TYPE TFT_320x480_CAP_LCD  // Sparkle or DIYMalls 3.5" ST7796 320x480 with GT911 capacitive touch
````
For Pico
````
#define DISPLAY_TYPE NO_DISPLAY  // for headless usage
#define DISPLAY_TYPE TFT_PICO_320x480_RES_LCD  // 3.5" 320x480 Waveshare with XPT2046 resistive Touch controller, IL:9488 display, usng TFT_eSPI lib
````

**********************************
### ESP32-WROOM32 CPU module.  Separate 4-line x 20-char LCD Display with PCF8572 I2C to parallel converter

The CPU module is the ESP32-WROOM-32 dual core module.  It can run off USB power or use an external power supply.  

Chip is ESP32-D0WD-V3 (revision v3.1) Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None Crystal is 40MHz

I am using this dev baseboard and CPU triple pack for $20 on Amazon.  

[ESP32-WROOM-32](https://www.amazon.com/dp/B0C5MJ6CPL)

<img width="1368" height="787" alt="image" src="https://github.com/user-attachments/assets/1eb15240-f0ed-4f7a-974d-e339b7ab1b55" />

**********************************
### IdeaSpark ESP32-WROOM32 with 1.9" 320x170 Color TFT Display.

This one has an onboard 1.9" ST7789 based TFT display, 170x320.  Very bright, sharp, many IO pins.

https://www.amazon.com/ESP32-Development-1-9-inch-LCD/dp/B0D6QXC813

<img width="575" height="388" alt="image" src="https://github.com/user-attachments/assets/a7f09238-a828-4f02-85a2-5920c11fdf7a" />

**********************************
### DIYMALLS ESP32-WROOM32 with 320x240 Color TFT with GT911 Capacitive Touch controller

This one is a 3.2" ST7789 display with GT911 capacitive touchscreen, 240x320.   Not as bright as the 1.9" but still good. You can use a MCP23017 port expander with this.  The RGB LED is on the front.

https://www.amazon.com/dp/B0CLGDHS16

<img width="980" height="655" alt="image" src="https://github.com/user-attachments/assets/3129fb19-bd0a-45e2-b737-a465e10a6b1b" />

**********************************
### Hoysond ESP32S - 480x320 3.5" Color Display with XPT2046 Resistive Touch Controller

This is a 3.5" ST7796 display with XPT2046 resistive touchscreen from Hosyond.  It has a few more IO pins then the 3.2".  At 320x480 px, it can run a scaled-up status bar and more characters per line in the CW scrolling area.   You can use a MCP23017 port expander with this.   The RGB LED is on the back.

https://www.amazon.com/Hosyond-320x480-Dual-core-Display-Arduino/dp/B0D93MBWC2

<img width="1126" height="1083" alt="image" src="https://github.com/user-attachments/assets/a124e209-00c6-4a60-bcba-1a72d27c739b" />

**********************************
### ESP32-3248S05C Clone - 480x320 3.5" Color Display with GT911 Capacitive Touch Controller

This is a 3.5" ST7796 display with GT911 capacitive touchscreen from multiple vendors.  It has fewer IO pins then the 3.5" Hoysond above, and same as the 3.2".  At 320x480px, it can run a scaled-up status bar and more characters per line in the CW scrolling area then the 320-240 models.  You can use a MCP23017 port expander with this (untested). The RGB LED is on the front.

https://www.amazon.com/DIYmalls-ESP-WROOM-32-Capacitive-ESP32-3248S035_C-Development/dp/B0C4KSKW96

<img width="700" height="598" alt="image" src="https://github.com/user-attachments/assets/ef2ce994-12d1-43c2-be43-208f3e333225" />

**********************************

### Waveshare 3.5" Resistive Touch Display Module for Pico (No CPU)

Waveshare 3.5 inch LCD Touch Display for Raspberry Pi Pico 480×320 Touchscreen 65K Colors IPS Display SPI Interface

<img width="574" height="552" alt="image" src="https://github.com/user-attachments/assets/b80b4f53-0a1d-4d5c-9854-a7e9f26ec4da" />

<img width="721" height="542" alt="image" src="https://github.com/user-attachments/assets/17aa97f9-dfb6-4e97-a7d1-61b5d9e43b1f" />

https://www.amazon.com/dp/B0953BL9WK


### Pico2 W CPU Module

I used 2 modules, the standard Raspberry Pi Pico 2 W (RP02350A) and the Waveshare RP2350B-Plus-W board which has more IO if needed.

https://www.amazon.com/dp/B0FK9PVBZJ

<img width="549" height="431" alt="image" src="https://github.com/user-attachments/assets/3b599a87-2e1d-4d5f-9c3e-ed07e8ad12f5" />
