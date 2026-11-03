For the most part I am using the PS2_Keyboard function assignments by default.

The K380 and Rii i8+ do not have all the keys a fullsize keyboard has.  

For the keyboard list below,

The Rii i8+ is missing SCROLL-LOCK, INSERT

The K380 is missing HOME, END, PgUP, PgDN, SCROLL-LOCK

Prosign related features are not enabled now.

    CTRL-A           Iambic A
    CTRL-B           Iambic B
    CTRL-C           Single Paddle
    CTRL-D           Ultimatic                            (if OPTION_NO_ULTIMATIC not set - enabled)
    CTRL-E           Set Serial Number
    CTRL-G           Bug
    CTRL-H           Toggle Hell Mode On/Off              (requires FEATURE_HELL - not enabled)
    CTRL-I           TX enable / disable
    CTRL-L           Toggle TFT Backlight Timeout if FEATURE_LCD_BACKLIGHT_AUTO_DIM enabled.
    CTRL-M           Set Farnsworth Speed (0 = disabled)  (requires FEATURE_FARNSWORTH - enabled)
    CTRL-N           Paddle Reverse
    CTRL-O           Toggle Sidetone On/Off  
    CTRL-Q           Start Beacon Mode on next boot.  Requires message in Memory #1 which is repeated.
    CTRL-S           CMOS Superkeyer Timing On/Off 
    CTRL-T           Tune
    CTRL-U           Manual PTT Toggle
    CTRL-W           Set WPM
    CTRL-Y           Cycle though GPS serial baud rate.  Choices are 4800, 9600, 38400, 57600, 115200.
    CTRL-Z           Toggle Autospace
    CTRL-F1          Switch to TX #1  
    CTRL-F2          Switch to TX #2 (number of transmitters depends on #define MAX_TX_PORTS value)
    CTRL-F3          Switch to TX #3
    CTRL-F4          Switch to TX #4
    CTRL-F5          Switch to TX #5
    CTRL-F6          Switch to TX #6
    CTRL-F8          Toggles a popup window displaying heading value every 1s (enabled with FEATURE_COMPASS)
    CTRL-F9          Toggle between 4 or 6 digit Grid Square. For 6 digits, you must have configured 6 or more digits or have GPS active
    CTRL-F10         Enable/Disable usage of Grid sources.  Dims clock if active to show data ignored.  Memories F11 and F12 are normal now.
    CTRL-F11         Enter grid square between 4-8 digits, or none to clear
    CTRL-F12         Enter Declination for compass feature.  Display is formatted for 3.2 digits but uses what you entered
    END              Send serial number no increment
    ESC              Stop sending and clear buffer, display screen
    F1, F2, F3..     Play memory 1, 2, 3...
    HOME             Reset timing settings
    INSERT           Send serial number and increment
    DELETE           Delete last character from CW send buffer if not sent yet
    LEFT ARROW       Decrease Dah to Dit Ratio
    PGDN             Decrease Sidetone Frequency
    PGUP             Increase Sidetone Frequency
    RIGHT ARROW      Increase Dah to Dit Ratio
    SCROLL LOCK      Prosign Next Two Characters (not enabled, no BT key exists on K380 or i8+ keyboards)
    SHIFT-BACKSPACE  Decrement serial number
    SHIFT-F1, F2...  Program Memory 1, 2...
    ALT-F1, F2...    Repeat Memory 1, 2...
    TAB              Pause Sending Immediately
    UP ARROW         Increase WPM    
    DOWN ARROW       Decrease WPM
    MUTE             The 'consumer" key with speaker icon for volume mute (when hardware uses a codec)
    VOL UP           The 'consumer" key with speaker icon for volume up (when hardware uses a codec)
    VOL DOWN         The 'consumer" key with speaker icon for volume down (when hardware uses a codec)
    


