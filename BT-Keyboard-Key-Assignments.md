My goal is to have the BT keyboard behave similar to the PS2 Keyboard code.   I have to remap key codes.  Ideally, I can translate key code values and just call a slightly modified existing PS2_keyboard service function and let it do the work.

For now I have assigned a few keys to do something useful and will update this page as I progress.

Oct 8 2025.  Added CLI mode access

    ‘\’ to enter CLI mode. 
    ‘ESC’ key to exit CLI mode.  

Nothing happens yet until I assign the keys to some function.  For now, I just print the key code, no CW is sent.  ESC to exit back to CW.

These keys below happen immediately (no CLI mode required), there is no UI indication today.

    Up arrow – increase WPM speed
    Dn arrow – Decrease WPM speed
    Left arrow – Decrease dit-dah ratio
    Right Arrow – Increase dit-dah ratio
