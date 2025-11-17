> [!NOTE]
>As of Nov 17, 2025, the precompiled .bin files have new offset numbers to use when flashing. Flash_Tool_Readme.txt has been updated.
>
>Use the numbers below:
    
    bootloader.bin      0x1000
    K3NG_Keyer.bin      0x10000
    partition-table.bin 0x800

One way to upload precompiled firmware is to use the Flash Download Tool documented on another Wiki page located here https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Using-the-Flash-Download-Tool.   

Use the steps to locate and download the precompiled firmware image files.

esptool is an alternate method that may be useful if the Flash Download Tool does not work for you.  Documentation on it is [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html)

You will need Python installed if it is not already, Python is linked in the first paragraph in the install text.

In this example, I cloned the repository to my D:\Documents\GitHub folder.  You may have chosen to just download the 3 needed files from the repository web page.

In the case a cloned GitHUb repository, the compiled files of interest are located in K3NG_Keyer_ESP32_BT_Keyboard\precompiled_images folder.  There you will find the file Flash_Tool_Readme.txt and several subfolders, each with a Display Model Name.  Choose the folder that matches your display model.

Here I am using the folder TEXT_I2C_4x20_LCD for the old school 4 line display connected vi an I2C bus.
    
    D:\Documents\GitHub\K3NG_Keyer_ESP32_BT_Keyboard\precompiled_images/TEXT_I2C_4x20_LCD>

I get this directory listing showing my bin files (the firmware of interest).  The file names wil lbe the same in each folder, only the folder name will be different.
    
    bootloader.bin
    K3NG_Keyer.bin
    partition-table.bin

Determine what COM port your CPU is on by looking at Device Manager Ports section. In my computer it is COM9 as seen in the screenshot below.  You can unplug and plug back in your CPU and watch which port comes and goes to help identify your CPU COM port used.

<img width="335" height="534" alt="image" src="https://github.com/user-attachments/assets/251d14c0-b436-4504-b02b-03ec25d16c98" />

You can check your connection to your CPU with this:

    esptool -p COM9 flash-id

I get this response on COM9:

<img width="867" height="295" alt="image" src="https://github.com/user-attachments/assets/e1bbd6c6-bc9c-4e6d-8fdb-11f1c9d15448" />

Run these 3 commands (substituting your COM port number) to upload your firmware:

    esptool -p COM9 write-flash 0x1000 bootloader.bin
    esptool -p COM9 write-flash 0x20000 K3NG_Keyer.bin
    esptool -p COM9 write-flash 0x9000 partition-table.bin

The offset numbers starting with 0x are found in the "Flash_Tool_Readme.txt" file.

You should see the tool outputs for all 3 files as shown here:

<img width="1032" height="765" alt="image" src="https://github.com/user-attachments/assets/ec206d08-f659-436a-b224-ec8a1be4c64a" />

``