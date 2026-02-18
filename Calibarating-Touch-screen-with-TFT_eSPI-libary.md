You may need to calibrate the touch points for your chosen screen.  

I used the below advice and program to set numbers used in this project for the Hoysond 3.5" display. There is no lvgl in my project but the commands are the same below.   The numbers I have may or may not work for you.   For my DIYMALLS 3.2" capacitive touchscreen I did not have to calibrate.

Note: The Pico TFT touchscreen I used (ILI9488 with XPT2046 touch controller) gave me wild numbers when IO ran the XXPT2046 cal function.  I experimentally determined the numbers and load them at startup.  You may need to teak them if the cal is off on your own display.

________________________

From https://github.com/Bodmer/TFT_eSPI/discussions/2293

You need to calibrate the screen in the rotation you will use. To do this run the Touch_calibrate sketch with the serial monitor window open and set to 115200 baud. When the calibration is complete the calibration parameters will be sent to the serial monitor window.

You then need to cut and paste those parameters into the lvgl sketch in the setup() section and call the setTouch calibrate function. For example:

    tft.begin();
    tft.setRotation( 0 );
    uint16_t calData[5] = { 285, 3593, 227, 3714, 4 };
    tft.setTouch(calData);
Then touches will then correspond to the correct area of the screen.

Different screens have different touch threshold values. the 600 is the threshold value, pressure values above this identify a touch event. Typically the low quality resisitance based screens are less sensitive at the corners so the value may need to be adjusted. You can see the raw (uncalibrated) x,y and touch pressure (z value) if you run the TFT_eSPI library diagnostic example "Test_Touch_Controller" and look at the serial monitor window output. Check the sensitivity in ALL corners and set the threshold just below the minimum. Too low and noise will trigger a false touch.