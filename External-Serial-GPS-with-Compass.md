I purchased this GPS puck 
https://www.amazon.com/dp/B08NY9JSZ3

<img width="725" height="391" alt="image" src="https://github.com/user-attachments/assets/21d10364-7009-4629-b2db-e3665b834d68" />

The specs are reported outdated and reviewers say the GPS inside is a U-Blox Neo-M10 with a magnetic compass IST8310 which has temperature compensation.  I2c address is 0x0E.   Default baud rate is 38400, N,8,1.

Here the old pic shows a Neo-M8 GPS

<img width="412" height="412" alt="image" src="https://github.com/user-attachments/assets/18ed8733-df32-4b19-896c-758447ff998e" />

I cut off the white JST connectors and soldered on a mini plastic waterproof 13pin circular connector plug.  A matching panel mount jack will go on the keyer enclosure.  The 13 pin connector is what I had in my junk box.

<img width="455" height="380" alt="image" src="https://github.com/user-attachments/assets/df99d441-af28-4576-a36c-bcd81b7f9c32" />

This is marketed to the drone market with wiring APM 2.8 compatible.  The wire colors and their function is also obvious from the internal picture as the PCB has pin function silk screening.   

<img width="424" height="378" alt="image" src="https://github.com/user-attachments/assets/fdb7e1c6-4180-47d4-ae57-b7b21d0a013d" />

I read the i2c compass and serial GPS NMEA data.  

Default declination is 0 degrees (so indicates magnetic north) and can be configured in keyer and options .h file.   Declination is added to indicate true north based on where you are in the world. If FEATURE_COMPASS is enabled, if Memory 11 is blank, then the default declination is copied into it at startup.  Ctrl-F12 stores your manually entered declination value into Memory 11. Memory 11 is what is used.  Ctrl-F7 will pop up a window and display the heading and declination value used twice a second, intended to be used for pointing VHF and microwave antennas (once calibration is sorted out).

The serial GPS is read continuously. The display time is updated every 1 second controlled by the GPS message arrival timing.  If time is not valid the displayed time turns gray. 

The displayed 8 digit grid square is updated when it changes, along with a single beep tone.  When there is loss of comms to the GPS or the GPS value is invalid, it turns gray and is filled in with the default grid from the keyer features and options header file. A manually entered grid can be entered into F11 as any normal memory. If you use Ctrl-F11, the value is validated, 4-8 places, alphanumeric, it is stored into EEPROM and shown in the status row. It overrides the GPS value, which in turn overrides the default value.


