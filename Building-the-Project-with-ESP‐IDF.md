For now, I am using 
Visual Studio Code with the ESP-IDF extension v2.0.1 (pre-release)
ESP-IDF v5.5.2 as of Dec 30, 2025.  
ESP-IDF v5.5.1 works fine.
Arduino-esp32 v3.3.6 (3.3.5 works also)

While you can compile this project with Arduino, I normally develop with ESP-IDF framework which gives me complete control, I can alter the source for the libraries easily which helps debugging. I also get fine grained control of debug info.  

Under ESP-IDF the i8+, K380s and K380 BT keyboards all work.  The BLE keyboards (K380s and i8+) do not reconnect for some reason so you have to reboot. The K380 is seamless.  Under Arduino on the i8+ BLE keyboard works as mentioned above and the Logi keyboards do connect, but do not work.  

In ESP-IDF, non-Espressif hosted libraries  (aka managed_components) are included the 'component' folders which are included in this repo and is parallel to the 'main' folder.  The library (aka component) TFT_eSPI is from my fork at https://github.com/K7MDL2/TFT_eSPI which has minor changes mostly around the User_Setup related files.

These are the external libraries I am using. They are included in this project so no action needed by you. More info below
    TFT_eSPI
    LiquidCrystal_I2C 1.5.0 by F Malpartida
    TAMC_GT911 ( gt911-arduino in the Arduino libraries folder)
    bt_keyboard (renamed to BTKeyboard in the Arduino libraries folder)
    IST8310
    TimeLib
    TinyGPSPlus-ESP32   
    MCP23017 

The remaining required libraries reside in the esp-idf managed_components folder which are not in this repo.  These are libraries that are hosted by Espressif and when listed in the project file idf_component.yml, they are automatically downloaded during a built or project configuration.  During builds they are version checked and reported.  In ESP-IDF you can use idf.py update_dependencies to update them. Many will appear in your install but the key ones I installed are:

    PCF8574 support is from esp-idf-lib_pcf8574 managed component v1.0.8.
    4x20 LCD support is from panigrah_esp32-idf-hd44780 managed component v0.0.3
    espressif_arduino-esp32 managed component v3.3.5

When you run an esp-idf build on the command line or in VS Code, these libraries are automatically populated if missing.   


