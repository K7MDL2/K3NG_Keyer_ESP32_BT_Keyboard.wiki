Welcome to the K3NG_Keyer_ESP32_BT_Keyboard wiki!

Use the pages in the index to the right for more detailed setup, flashing and hardware information

I am only documenting changes unique to the ESP32 and BT keyboard.  The main reference is the original K3NG GitHub web site Wiki Pages and support forums.

https://github.com/k3ng/k3ng_cw_keyer  main page and code

https://github.com/k3ng/k3ng_cw_keyer/wiki  Wiki extensive pages

This version is based on an early 2022 fork modified for the ESP32 though it should still work on other CPUs as before (not tested).  For other model CPUs I suggest using the original K3NG repo, it will have all the latest updates for your board, if any.  

I merged selected changes from the original K3NG Keyer repo as of mid-January 2026 into the current code.  This was a hand edit, I did not port changes that looked like they did not apply to a ESP32 CPU.   There were a few WinKey updates among the ones I did merge in.  

I have not tested using this with a logger like N1MM+.  I only using used the serial terminal command line interface in a terminal window.  There are likely some Debug or Info messages displayed on the terminal that might confuse a logger.  If using the esp-idf IDE monitor, you could see warning messages about LEDc channel pin conflict for sidetones.  You can recompile under esp-idf with all debug shut off (use menuconfig UI).   These do not show up in non esp-idf terminals.

I have not tested a 2nd USB serial port as there is none on ESP32-WROOM32 without adding a TTL to USB serial adapter and finding spare pins for a new port.  The GPS is using hardware serial pins at TTL level (3.3V).   

See the READ.ME page and the change notes Wiki Page for info that does not appear in the other Wiki pages.  

This project is built under ESP-IDF.  While it can be built under the Arduino IDE, the Logitech BT Keyboards do not work.  The Rii i8 BLE mini keyboard does. 

I am only testing K3NG Features I use.  There are many features I will never test, especially for the text LCD displays.  You can look at the .h files to see what pins and feature/options I have set.  If you would like me to enable a Feature by default, or test/fix it, please open a new Issue (as bug or enhancement) and I will see it and then comment and/or take action if I can.

To configure for one of the supported displays, see this Wiki page: https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Select-Display-Type-for-Build

I have been moving to break out more cleanly things like display resolution vs touch controller, vs button format, and other features like port expander and GPS.  The goals is to be able to add new controllers and resolutions in combo with existing ones where possible through config settings.
