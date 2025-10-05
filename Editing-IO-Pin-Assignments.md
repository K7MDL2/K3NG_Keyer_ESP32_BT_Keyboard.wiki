These are the pin assignments in the code.

    int pin = 2 ;                  // blink the LED for now...
    int tpin = 25;                 // tone pin - hook to a piezo buzzer - use a 47ohm resistor in series if using a speaker
    int spin = 26;                 // speed sense switch (not used for now)

tpin is a PWM pin at 3.3VDC.  I hooked it directly to a piezo buzzer.

spin is not used yet.

The onboard LED flashes the dits and dahs.  My board has an onboard blue LED.

Pitch and WPM is"
unsigned int freq = 700;
unsigned int wpm = 13;
int ditlen = 1200 / wpm;

If you are using the precompiled images then the above values are what is set.   Eventually I will add the ability to change the speed, pitch, and likely adding an LCD display touchscreen.  Then macros and memories can be displayed and edited.