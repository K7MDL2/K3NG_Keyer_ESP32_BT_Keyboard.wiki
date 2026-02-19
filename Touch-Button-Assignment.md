There are 16 predefined buttons.  There are 2 ways to present the buttons.

1. Single panel of 16. Gives instant access to all buttons. A stylus is useful if you have big fingers.
2. Up to 4 rows of 4 buttons. With fewer buttons they can be much larger.  The first key is always the row select key labeled F1 to F4, one for each row.  The remaining 4 buttons are assignable.  Rows can be limited from 1 to 4 by a config parameter.  This is useful if you only desire a few buttons and do not need the rest.  You can prioritize the list of 16 buttons in config and only the ones fitting into the first rows up to the row limit will be presented.

The relevant config parameters are:

In keyer_features_and_options.h:  (_esp32_dev or _pico as appropriate)
````
#define TOUCH_BUTTON_16  // Put up a single panel of 16 button vs cycling though 4 rows of 4 buttons each.  Must have FEATURE_TOUCH_DISPLAY enabled.
#define BUTTON_ROWS 2    // 1-4 rows allowed. Ignored if TOUCH_BUTTON_16 enabled. Must have FEATURE_TOUCH_DISPLAY enabled.
````
In keyer_settings.h:  (_esp32_dev or _pico as appropriate)
````
#define BUTTON_ASSIGNMENTS  // use configurable button assignments

#ifdef BUTTON_ASSIGNMENTS
// You can assign the 16 predefined buttons to 16 button positions. When used in combination with BUTTON_ROWS, 
//   you assign your top priority buttons first in the list. 
// BUTTON_ROWS will cut off the visible buttons in the list at 4, 8, 12 or show all 16 buttons
// If you have BUTTON_ROWS == 2, only the top 8 buttons (B1-B8) will show. The rest are unavailable on screen and ignored.

// Available button labels you can assign are in a 16-member array below
// Arrange the 16 labels into one of the 16 array positions below as you desire.  
// There cannot be any typos and there must be exactly 16 or you will get compile errors

// Labels: BUTTON_PAUSE, BUTTON_TX_ENABLE, BUTTON_WPM_UP, BUTTON_WPM_DN, BUTTON_MEM_1, BUTTON_MEM_2, BUTTON_MEM_3, BUTTON_MEM_4,
//         BUTTON_MEM_5, BUTTON_MEM_6, BUTTON_MEM_7, BUTTON_MEM_8, BUTTON_MEM_LIST, BUTTON_SIDETONE_EN, BUTTON_TUNE, BUTTON_TX_SELECT
// Put them in your priority order.  Use the '\' char at the end of each of the first 3 lines to break the long line into multiple lines

  #if defined (FEATURE_TFT_320x480_CAP_LCD) || defined(FEATURE_TFT_HOSYOND_320x480_LCD)
    #define BUTTON_ASSIGNMENT_ORDER { BUTTON_MEM_1, BUTTON_MEM_2, BUTTON_MEM_3, BUTTON_MEM_4, \
                                      BUTTON_MEM_LIST, BUTTON_TUNE, BUTTON_WPM_UP, BUTTON_WPM_DN, \
                                      BUTTON_MEM_5, BUTTON_MEM_6, BUTTON_MEM_7, BUTTON_MEM_8, \
                                      BUTTON_PAUSE, BUTTON_TX_ENABLE, BUTTON_TX_SELECT, BUTTON_SIDETONE_EN }
  #else
    #define BUTTON_ASSIGNMENT_ORDER { BUTTON_PAUSE, BUTTON_TX_ENABLE, BUTTON_WPM_UP, BUTTON_WPM_DN, \
                                      BUTTON_MEM_1, BUTTON_MEM_2, BUTTON_MEM_3, BUTTON_MEM_4, \
                                      BUTTON_MEM_5, BUTTON_MEM_6, BUTTON_MEM_7, BUTTON_MEM_8, \
                                      BUTTON_MEM_LIST, BUTTON_TUNE, BUTTON_TX_SELECT, BUTTON_SIDETONE_EN }
  #endif  // end custom button list
#endif  // end BUTTON_ASSIGNMENTS
````

In the above example I have a conditional compile statement that has different button assignments for 2 particular display types.  All other types will get the 2nd assignment order.  Further, those 2 display types also have BUTTON_ROWS == 2 configured so only the buttons in the first 2 rows will show on them.  The others have BUTTON_ROW = 4 so all buttons will show in 4 rows.

When TOUCH_BUTTON_16 is enabled, BUTTON_ROWS has no effect but the button order in the list is still applied.

