These are the primary pin assignments I used.  They are defined in the keyer_pin_settting_esp32_dev.h file and you can change them to suit your needs.

    #define bt_keyboard_LED 2  // indicates BT keyboard connection status
    #define paddle_left 25         // Pin must have internal pullup or else an external 10k Pullup. 32 can be used as touch paddle on ESP32 platform      //SP5IOU 20220201
    #define paddle_right 26        // Pin must have internal pullup or else an external 10k Pullup. 33 can be used as touch paddle on ESP32 platform //SP5IOU 20220201
    #define tx_key_line_1 17        // (high = key down/tx on)
    #define tx_key_line_2 0 
    #define tx_key_line_3 0
    #define tx_key_line_4 0
    #define tx_key_line_5 0
    #define tx_key_line_6 0
    #define sidetone_line 14       // connect a speaker for sidetone
    #define potentiometer 36       //ADC1_0 - VN pin // Speed potentiometer (0 to 3.3V) Use pot from 1k to 10k
    #define ptt_tx_1 16             // PTT ("push to talk") lines
    #define ptt_tx_2 0             //   Can be used for keying fox transmitter, T/R switch, or keying slow boatanchors
    #define ptt_tx_3 0             //   These are optional - set to 0 if unused
    #define ptt_tx_4 0
    #define ptt_tx_5 0
    #define ptt_tx_6 0
    #define tx_key_dit 0            // if defined, goes active for dit (any transmitter) - customized with tx_key_dit_and_dah_pins_active_state and tx_key_dit_and_dah_pins_inactive_state
    #define tx_key_dah 0            // if defined, goes active for dah (any transmitter) - customized with tx_key_dit_and_dah_pins_active_state and       tx_key_dit_and_dah_pins_inactive_state

There are more in the .h file.

The ESP has 3.3VDC IO pins.  I hooked a buzzer directly to a piezo buzzer on pin 14.  The onboard Blue LED is used to show Bluetooth Keyboard connection status.

If you are using the precompiled images then the values are whatever I have set.   

