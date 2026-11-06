You can build this project with Arduino IDE (2.3.8) and it will work on all models I tested with the following limitations:

>[NOTE]
As of Nov 3, 2026, There are many changes, mostly for the Pico but apply to the ESP32 also. 

One big change that affects this page is that all libraries will be self-contained. There will no longer be a need to copy or download any Arduino libraries, everything is in the project repo or in the arduino-pico lib or esp32 managed libs.  Some of the libraries have been modified.  The project libraries have priority over local Arduino libs.


For Pico: 
Arduino IDE works fine.  Both BT classic and BLE keyboards work.  BLE will reconnect automatically. BT Classic requires the keyboard pairing button be pressed on connection, but no pin code is required and it is decently fast.  Hopefully this can be fixed.  The USE_BLE define set BLE or BT.  Pico can only do one or the other (today).  

For ESP32:
* When built in the Arduino IDE or CLI, there is 1 BT keyboard known to work, the Rii i8+, which has BLE capability.  Some versions of the keyboard model appear to have dropped the BT capability. You do not need to pair it each time you boot up to connect which is nice, but it does not reconnect on loss of connection, you have to reboot the CPU.  If you do not need a BT keyboard, you can turn the BT Feature OFF and speed up bootup time.  There is no harm in leaving BT feature turned on (default) even if you do not use a BT keyboard today just takes several seconds at startup while it searches for a BT keyboard.  The ESP32 will connect to either BT or BLE.  It is possible to have both connected at the same time.

For the Pico and ESP32, There is no need to modify the keyer_hardware.h file, I use board package variables to detect the platform in use.  I have both ESP-IDF on the ESP32 and Arduino IDE up with the Pico and can compile the same source at the same time, they do not intermix.  The main.ino stub is used by Arduino and ignored by ESP-IDF.   You should be able to have 2 instances of Arduino IDE up, one for each platform and compile those at the same time also.

You will need to copy and edit some library files, procedure is below.

### Some context: The ESP-IDF environment 

I use ESP-IDF for all development which gives me complete control, I can alter the source for the libraries easily which helps debugging. I also get fine grained control of debug info.  As of Jan 31, 2026, I am using Visual Studio Code with the ESP-IDF extension and ESP-IDF V5.5.2. I also use Arduino-esp32 library 3.3.6.  Under ESP-IDF the i8+, K380s and K380 keyboards all work, except the BLE keyboards (K380s and i8+) do not reconnect for some reason.  The K380 is seamless.  Under Arduino only the i8+ works as mentioned above.

For Arduino IDE (2.3.10+) you load the ESP32 board package, 3.3.10+ (including 4.0 beta/alhpa) using the Arduino Board Manager as ESP32 Note that 3.3.7 broke BT for me so suggest the newest when possible.

The IDE v2.3.7 IDE has a problem downloading the large ESP32 package and times out.  This has been fixed in IDE 2.3.8+.

In ESP-IDF non-Espressif hosted libraries are included the 'component' folders which are included in this repo and is parallel to the 'main' folder.  

Note: ESP32 compiled under ESP-IDF uses the component library.  ESP32 and PICO compiled under Arduino use the standard Arduino Documents/Arduino/libraries path.

The library (aka component) TFT_eSPI is from my fork at https://github.com/K7MDL2/TFT_eSPI which has minor changes mostly around the User_Setup related files and some small fixes.

I use these external libraries.  More info below.  Some maybe newer than listed below.

    TinyGPSPlus-ESP32 (0.0.2 by Mikal Hart) for ESP32
    TinyGPSPlus (1.0.3 by Mikal Hart) for Pico
    MCP23017 (2.0.0 by Bertrand Lemasle)
    TAMC_GT911 (1.0.2 by TAMC). If you copy it from components\gt911-arduino note the folder name change
    Time (aka TimeLib 1.6.1 by Michael Margolis)
    TFT_eSPI (2.5.43  by Bodmer)
    LiquidCrystal_I2C (1.5.0 by F Malpartida) (there are several versions of this out there by same or similar name
    bt_keyboard (0.1 by Guy Turcotte, renamed to BTKeyboard in the Arduino libraries folder - https://github.com/turgu1/bt-keyboard)
    IST8310 (https://github.com/[Srijal97/IST8310](https://github.com/Srijal97/IST8310))

### Using Arduino IDE

1. Clone this keyer repo to your computer.  Having already built this under ESP-IDF, I convert to Arduino doing these steps:

>[NOTE]  Skip this step for Nov 2026 build and later!
2. Install the needed libraries by copying them from this repo's 'components' folder to your Arduino\libraries folder.  You will see these external libraries (among others) reported at the end of a successful compile.  Some are only loaded when needed such as the GT911 for the 3.2" and HD44780 for the Text LCD.

    - Using library BTKeyboard at version 0.1 in folder: D:\Documents\Arduino\libraries\BTKeyboard
    - Using library TFT_eSPI at version 2.5.43 in folder: D:\Documents\Arduino\libraries\TFT_eSPI
    - Using library MCP23017 at version 2.0.0 in folder: D:\Documents\Arduino\libraries\MCP23017
    - Using library Time at version 1.6.1 in folder: D:\Documents\Arduino\libraries\TimeLib
    - Using library TinyGPSPlus at version 1.0.3 in folder: D:\Documents\Arduino\libraries\TinyGPSPlus
    - Using library TAMC_GT911 at version 1.0.2 in folder: D:\Documents\Arduino\libraries\gt911-arduino
    - Using library IST8310 in folder: D:\Documents\Arduino\libraries\IST8310 (legacy)
    - Using library LiquidCrystal I2C at version 1.5.0 in folder: D:\Documents\Arduino\libraries\LiquidCrystal_I2C

TAMC_GT911 (installs as gt911-arduino in the libraries folder) used for the capacitive touchscreen models. It uses an I2C GT911 touch controller.  The 3.5" Hoysond uses a XPT2046 touch controller and shares the SPI bus with the display.  TFT_eSPI has built in support for this.

Copy or install the libraries to documents/Arduino/libraries folder:

   You can use Arduino IDE Library Manager feature install some of these libraries, or copy them from the components folders like the rest.
   - TinyGPSPlus-ESP32 (0.0.2 by Mikal Hart) for ESP32
   - TinyGPSPlus (1.0.3 by Mikal Hart) for Pico
   - MCP23017 (2.0.0 by Bertrand Lemasle)
   - TAMC_GT911 (1.0.2 by TAMC). If you copy it from components\gt911-arduino note the folder name change
   - Time (1.6.1 by Michael Margolis)

These libraries you need to copy from the components folder as they are not found in the Arduino Library Manager

   - Copy components\IST8310 to Arduino libraries folder IST8310
   - Copy components\LiquidCrystal_I2C to Arduino libraries folder LiquidCrystal_I2C
   - Copy components\bt_keyboard folder to Arduino libraries folder BTKeyboard  - note the folder name change
   - Copy the BTKeyboard\src files up one level to \BTKeyboard folder.  You can delete src or not.
   - Copy components\TFT_eSPI folder to Arduino libraries folder TFT_eSPI
   - Copy components\TFT_e_SPI_Custom_Config files (not the folder) into libraries\TFT_eSPI\User_Setups folder
   
3. Open Arduino IDE

4. In File->Preferences->Settings edit the 'Additional boards manger URLs:' field to add these to what may already exist.  A comma separates each URL.
````
    https://dl.espressif.com/dl/package_esp32_index.json
    https://espressif.github.io/arduino-esp32/package_esp32_index.json
    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
````
5. Install esp32 by Espressif System board package.  I am using 4.0.0

6. In the Arduino IDE Tools menu I use these settings for all boards.  The 1.9" is actually a 16MB board, the rest are 4MB.  Note the partition Type is set to 'Huge APP'.

<img width="366" height="504" alt="image" src="https://github.com/user-attachments/assets/5d9159d3-af2e-415b-bc31-7f3a84722e04" />

7. Choose one of the display types by uncommenting it.  This is in the keyer_features_and_options_esp32_dev.h file.  Note the M5Stack is not working yet.
 
<img width="1343" height="280" alt="image" src="https://github.com/user-attachments/assets/f71366d5-4f47-45de-ac39-64442d46ebbf" />

8. Compile and run.  Assuming BT is enabled (default) you will see a startup screen on the display and on the serial terminal y will see it list discovered BT and BLE devices.  If it finds none, it says so then begins normal keyer operation.  You can use the serial terminal to see status, do code practice training, configure things, program memories, play memories, send CW, or use the straight key if enabled, and the paddles if connected.  Some uses only use a keyboard or their logging program keyer support.

<img width="1190" height="412" alt="image" src="https://github.com/user-attachments/assets/540cebeb-9910-457f-a4e4-88b9895a5266" />

