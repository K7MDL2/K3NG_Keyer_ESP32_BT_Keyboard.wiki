> [!NOTE]
>As of Dec 31, 2025, the precompiled .bin files have new offset numbers to use when flashing. Flash_Tool_Readme.txt has been updated.
>
>Use the numbers below to enter into the tools described below:
    
    bootloader.bin      0x1000
    K3NG_Keyer.bin      0x20000
    partition-table.bin 0x9000

Between Nov 17, 2025 and Dec 31, the precompiled .bin files have these offset numbers to use when flashing. Use the numbers below:
    
    bootloader.bin      0x1000
    K3NG_Keyer.bin      0x10000
    partition-table.bin 0x8000

If you are not into software development, do not fear!

You do not need to install the esp-idf development environment to flash the latest firmware onto your CPU module.  Espressif has a firmware flashing tool that runs on Windows.  The link below explains how to use the tool and has the link to download the tool.  The zip file sets off a false positive on virus scan.  The .exe file inside the zip is signed and checks out fine, this is a documented issue.

https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html

Using the tool is pretty simple for our needs.  In the repository I have firmware folders containing image files you need to upload to the CPU. The folders may be old or new versions for specific hardware. Choose the one that matches your hardware and feature needs.  I do not know yet if variations in available hardware will break things.  

Assuming you have compatible hardware, lets flash the firmware onto it.

1. Download the folder file containing the precompiled firmware files for your hardware. The folder name is self-describing, I will refer to these as the firmware folder.  The filenames within each firmware folder are normally identical.  The firmware folders are located here:  https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/tree/main/precompiled_images.  There will be several subfolders, one for each display model supported.

There is a readme file with the filenames and offset numbers to enter into the tool for 3 files that get downloaded to the CPU. The above application image shows the 3 files.  

Below are Flash Download Tool screen shots from my system.   

2. Unzip the flash tool and run flash_download_tool_3.9.9_R2.exe (or newer version possibly).   It will raise a small dialog box with 3 choices.

<img width="221" height="213" alt="image" src="https://github.com/user-attachments/assets/8e8d0f5d-7f44-4564-a328-bd8a8e436861" />

1. Choose Chip Type = ESP32
2. WorkMode = Develop
3. LoadMode = UART

The main application interface will now open.  The filename boxes will initially be blank. Here I have entered the filenames described in steps below along with memory location data called offsets.

_**Be sure to use the offset listed at the top of this page relevant to the image date you are using.  They change periodically.  The images are just an example.**_

<img width="841" height="693" alt="image" src="https://github.com/user-attachments/assets/9c4fc45a-60f4-4fb7-8a6c-59917c3d6a1a" />

3. Configure the Bootloader file: Click the 3 dots on the 1st line to navigate to your firmware folder and select the bootloader.bin file then enter the offset (the right column) number noted in the Readme file. These could change with board model.

4. Configure the Application file: Click the 3 dots on the 2nd line to navigate to your firmware folder and select the K3NG-Keyer.bin file then enter the offset number noted in the Readme file.  The name in the firmware folder and associated Readme may be different than what I showed above.

5. Configure the Partition Table CSV file: Click the 3 dots on the 3rd line to navigate to your firmware folder and select the partition-table.bin file then enter the offset number noted in the Readme file.  The name in the firmware folder and associated Readme may be different than mine above. 

6. The radio buttons for SPI Speed should be default at 40MHz.  SPI Mode should be default with DIO.  The DoNotChgBin box is checked.

7. Plug a USB cable into your PC and the CPU UART, often labeled COM on the CPU silkscreen.  Find the COM port number Windows assigned in Device Manager.  Now select that COM port in the pick list in the lower right corner.  If using a single USB port device then press and hold for several seconds the reset/boot mode button, to put it into programming mode.  

8. Set Baud Rate to 115200 Baud.

9. There will be a green "IDLE" status.  Click on the START button to begin flashing.

10. A green progress bar updates until it is done in about 60 seconds.

<img width="841" height="693" alt="image" src="https://github.com/user-attachments/assets/2c66570e-c9da-421e-92f4-efd1f4926aed" />

11. The IDLE status eventually turns to a CYAN colored "FINISH".  Hit stop to return to IDLE status.

<img width="841" height="693" alt="image" src="https://github.com/user-attachments/assets/19ce5f46-fa79-49fc-96b0-1936000afbaf" />

12. Open a terminal program such as HyperTerm or puTTY on the same com port used for flashing the CPU.  Set baud to 115200.  You should see debug and status text from the CPU.  IF using ESP-IDF in Visual Studio, you can open the Monitor there.  Can also use the Serial Monitor in Arduino IDE.
