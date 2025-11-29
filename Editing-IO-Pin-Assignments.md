These pin assignments for each CPU differ and are assigned in "keyer_pin_settting_esp32_dev.h" file.  You can change them to suit your needs.  Some pins like 35-39 are input only and have no pullup feature.

Here is an example from the 3.2" display.  Note the #ifdef FEATURE_MCP23017_EXPANDER section.  The paddle and straight key are assigned to MCP23017 pins.  There are 16 pins, 0-15.  Here the paddles are on pins 0 and 1, the straight key on pin 2.  They are interrupt enabled so fast.

    ...
    #elif defined (FEATURE_TFT7789_3_2inch_240x320_LCD)   // for DIY Malls 3.2" 320x240 TFT st7789
    #define bt_keyboard_LED 17 // indicates BT keyboard connection status - pin 17 on 3.2" DIY malls st7789 TFT is BLUE
    
      #ifdef FEATURE_MCP23017_EXPANDER
         #define MCP23017_INTA_GPIO 35 // input only, no pullup on this pin
         #define paddle_left     MCP23017_PIN0 // expander pin 0
         #define paddle_right    MCP23017_PIN1 // expander pin 1
         #ifdef FEATURE_STRAIGHT_KEY
            #define pin_straight_key  MCP23017_PIN2 // expander pin 2
         #endif //FEATURE_STRAIGHT_KEY
      #else
         #define paddle_left     3 
         #define paddle_right    5 
         #ifdef FEATURE_STRAIGHT_KEY
            #define pin_straight_key  25
         #endif //FEATURE_STRAIGHT_KEY
       #endif

    #define tx_key_line_1   16 // (high = key down/tx on) (16 on 3.2" DIY malls st7789 TFT, green LED)
    #define sidetone_line   26 // connect a speaker for sidetone
    #define potentiometer    0 //A3 - VN pin // Speed potentiometer (0 to 3.3V) Use pot from 1k to 10k
    #define ptt_tx_1         4 // PTT ("push to talk") lines   (4 on 3.2" DIY malls st7789 TFT, red LED)
    #define tx_inhibit_pin   0 //13 ((2, 27, 12-15 used for 3.2" DIY Malls st7789 TFT)
    #define tx_pause_pin     0 //14 
    #else ...


The ESP has 3.3VDC IO pins.  

I hooked a piezo buzzer directly to the sidetone_line pin. Some of the boards have a small speaker amplifier that I used.

The onboard Blue LED is used to show Bluetooth Keyboard connection status.

If you are using the precompiled images then the values are whatever I have set.   

