

This option can be enabled to permit the user to specify a custom line of text that is displayed on the screen as the keyer starts up.

Firstly, to use this option your keyer implementation requires a screen.

The option OPTION_PERSONALIZED_STARTUP_SCREEN is in the file _keyer_features_and_options.h_ and needs to be enabled by uncommenting that line.

The custom text string is defined in _keyer_settings.h_ in the line -

**#define custom_startup_field "AB1XYZ Bob"**

AB1XYZ Bob, is just an example of a callsign and name to display. You can change the text enclosed in double quotations to anything you want. Take care to ensure that the length of that custom text string (excluding the double quotation characters) is no more than the number of columns on the display.

The custom text string is displayed, centre aligned, on the second or third line of the display. Which line will depend on the number of lines that the screen has. The number of rows on the display is set with the parameter LCD_ROWS in the file _keyer_settings.h_

The code checks if the number of rows specified for the display is just two lines. If so, then saying 'hi' on the second line takes precedence and we do not display the custom text string. However, if we are not saying 'hi' (for this you need to enable the option #define OPTION_DO_NOT_SAY_HI in _keyer_features_and_options.h_) then we can display the custom text string on the second line of a two line display.

If the display is specified to have three or more lines then the custom line of text is displayed on the third line (and we can still say 'hi' on the second line) and if we have four or more lines then, then additionally, for information, the code version is displayed on the fourth line.

No checking of the custom text string length is performed. So it is the responsibility of the end user to take care that the custom text string length does not exceed the number of columns on the display.
