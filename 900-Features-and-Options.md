There are several features that can be enabled and options chosen to enhance your K3NG keyer. Below are the possible features and options that can be selected.

To enable either a feature or an option, they must be uncommented. This is done by removing the // at the beginning of the line.

Generally, FEATURES add more bytes to the compiled binary (the code size becomes larger), OPTIONS change code behaviour

This document is a work in progress. Feel free to help by copying appropriate contents at [the blog](http://blog.radioartisan.com/arduino-cw-keyer/) into a new page and link the appropriate feature to it.

| Features | Notes |
| ---- |:---------------|
|[FEATURE_COMMAND_BUTTONS](https://github.com/k3ng/k3ng_cw_keyer/wiki/300-Feature:-Buttons) | Enable command buttons 
|[FEATURE_COMMAND_LINE_INTERFACE](https://github.com/k3ng/k3ng_cw_keyer/wiki/310-Feature:-Command-Line-Interface) | Enable command line interface over serial connection
|[FEATURE_MEMORIES](https://github.com/k3ng/k3ng_cw_keyer/wiki/350-Feature:-Memory) | on the Arduino Due, you must have FEATURE_EEPROM_E24C1024 and E24C1024 EEPROM hardware in order to compile this
|[FEATURE_MEMORY_MACROS](https://github.com/k3ng/k3ng_cw_keyer/wiki/350-Feature:-Memory) | provides for the use of macros that can be used and stored in memory
|[FEATURE_WINKEY_EMULATION](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | disabling Automatic Software Reset is highly recommended (see documentation)
|FEATURE_BEACON | enables the use of the keyer as a beacon code generator. Beacon message in memory 1
|FEATURE_CALLSIGN_RECEIVE_PRACTICE | 
|FEATURE_POTENTIOMETER | Speed control, if enabled, must have pot connected or false wpm will trigger changes randomly
|[FEATURE_SERIAL_HELP](https://github.com/k3ng/k3ng_cw_keyer/wiki/310-Feature:-Command-Line-Interface) | show help for command line interface
|[FEATURE_HELL](https://github.com/k3ng/k3ng_cw_keyer/wiki/395-Feature:-Hellschreiber) | 
|[FEATURE_PS2_KEYBOARD](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse) | Use a PS2 keyboard to send code - Change keyboard layout (non-US) in K3NG_PS2Keyboard.h.  Additional options below.
|[FEATURE_USB_KEYBOARD](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse) | Use a USB keyboard to send code - Uncomment three lines in k3ng_keyer.ino (search for note_usb_uncomment_lines)
|[FEATURE_CW_COMPUTER_KEYBOARD](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse) | Have an Arduino Due or Leonardo act as a USB HID (Human Interface Device) keyboard and use the paddle to "type" characters on the computer
|FEATURE_DEAD_OP_WATCHDOG | if more than 100 consecutive elemts are sent then it is assumed the operator has gone to sleep at the key
|FEATURE_AUTOSPACE | enables the autospace feature
|[FEATURE_FARNSWORTH](https://github.com/k3ng/k3ng_cw_keyer/wiki/362-Feature:-Farnsworth) | enables the Farnsworth timing feature
|FEATURE_DL2SBA_BANKSWITCH | Switch memory banks feature as described here: http://dl2sba.com/index.php?option=com_content&view=article&id=131:nanokeyer&catid=15:shack&Itemid=27#english
|[FEATURE_LCD_4BIT](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display) | classic LCD disidefplay using 4 I/O lines
|[FEATURE_LCD_8BIT](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display) | classic LCD display using 8 I/O lines instead of 4 - same wiring plus lcd_d0-lcd_d3
|[FEATURE_LCD_ADAFRUIT_I2C](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display) | Adafruit I2C LCD display using MCP23017 at addr 0x20
|[FEATURE_LCD_ADAFRUIT_BACKPACK](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display) | Adafruit I2C LCD Backup using MCP23008
|[FEATURE_LCD_YDv1](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display) | YourDuino I2C LCD display with old LCM 1602 V1 ic
|[FEATURE_LCD1602_N07DH](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display) | http://linksprite.com/wiki/index.php5?title=16_X_2_LCD_Keypad_Shield_for_Arduino
|[FEATURE_CW_DECODER](https://github.com/k3ng/k3ng_cw_keyer/wiki/385-Feature:-CW-Decoder) | Decode CW into the keyer
|FEATURE_SLEEP | go to sleep after x minutes to conserve battery power (not compatible with Arduino DUE, may have mixed results with Mega and Mega ADK)
|FEATURE_ROTARY_ENCODER | Use a rotary encoder for speed control
|FEATURE_CMOS_SUPER_KEYER_IAMBIC_B_TIMING | 
|[FEATURE_USB_MOUSE](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse) | Uncomment three lines in k3ng_keyer.ino (search for note_usb_uncomment_lines)
|FEATURE_CAPACITIVE_PADDLE_PINS | remove the bypass capacitors on the paddle_left and paddle_right lines when using capactive paddles
|FEATURE_LED_RING | Mayhew Labs Led Ring support for rotary encoder
|FEATURE_ALPHABET_SEND_PRACTICE | enables command mode S command - created by Ryan, KC2ZWM
|FEATURE_PTT_INTERLOCK | 
|FEATURE_QLF | enables QLF sending (sending with the left foot)
|FEATURE_EEPROM_E24C1024 | for use on an Arduino Due (which has no EEPROM), you must have E24C1024 EEPROM hardware in order to compile this
|FEATURE_STRAIGHT_KEY | 
|FEATURE_DYNAMIC_DAH_TO_DIT_RATIO | 
|FEATURE_PADDLE_ECHO | 
|FEATURE_STRAIGHT_KEY_ECHO |
|FEATURE_AMERICAN_MORSE |
|FEATURE_4x4_KEYPAD | using an external 4x4 keypad to play memories, keypad keys are custom programmable
|FEATURE_3x4_KEYPAD | using an external 3x4 keypad to play memories, keypad keys are custom programmable
|FEATURE_SEQUENCER | enables the sequencer feature
|[FEATURE_COMMAND_LINE_INTERFACE_ON_SECONDARY_PORT](https://github.com/k3ng/k3ng_cw_keyer/wiki/310-Feature:-Command-Line-Interface) | Activate the Command Line interface on the secondary serial port
|[FEATURE_SO2R_BASE](https://github.com/k3ng/k3ng_cw_keyer/wiki/298-YCCC-SO2R-Mini-Hardware) | SO2R Box base protocol extensions for a true two-radio controller build
|[FEATURE_SO2R_SWITCHES](https://github.com/k3ng/k3ng_cw_keyer/wiki/298-YCCC-SO2R-Mini-Hardware) | SO2R Box TX and RX switches, used with FEATURE_SO2R_BASE
|[FEATURE_SO2R_ANTENNA](https://github.com/k3ng/k3ng_cw_keyer/wiki/298-YCCC-SO2R-Mini-Hardware) | SO2R Box antenna switching, used with FEATURE_SO2R_BASE


| Options | Notes |
| --- |:----------------|
|OPTION_SUPPRESS_SERIAL_BOOT_MSG | suppresses the boot message when connected by a serial port
|OPTION_INCLUDE_PTT_TAIL_FOR_MANUAL_SENDING | include PTT tail timing for manual sending
|OPTION_EXCLUDE_PTT_HANG_TIME_FOR_MANUAL_SENDING | include PTT hang time for manual sending
|[OPTION_WINKEY_DISCARD_BYTES_AT_STARTUP](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | if ASR is not disabled, you may need this to discard errant serial port bytes at startup
|[OPTION_WINKEY_STRICT_EEPROM_WRITES_MAY_WEAR_OUT_EEPROM](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | 
|[OPTION_WINKEY_SEND_WORDSPACE_AT_END_OF_BUFFER](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | 
|[OPTION_WINKEY_STRICT_HOST_OPEN](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | require an admin host open Winkey command before doing any other commands
|[OPTION_WINKEY_2_SUPPORT](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | comment out to revert to Winkey version 1 emulation
|[OPTION_WINKEY_INTERRUPTS_MEMORY_REPEAT](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | 
|[OPTION_WINKEY_2_HOST_CLOSE_NO_SERIAL_PORT_RESET](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | activate this when using Winkey 2 emulation and Win-Test
|[OPTION_WINKEY_FREQUENT_STATUS_REPORT](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | activate this to make Winkey emulation play better with RUMlog and RUMped
|[OPTION_WINKEY_IGNORE_LOWERCASE](https://github.com/k3ng/k3ng_cw_keyer/wiki/370-Feature:-Winkey) | Enable for typical K1EL Winkeyer behavior (use for SkookumLogger version 1.10.14 and prior to workaround "r" bug)
|[OPTION_WINKEY_BLINK_PTT_ON_HOST_OPEN](https://github.com/k3ng/k3ng_cw_keyer/wiki/225-Sidetone,-PTT,-and-TX-Key-Lines) | blinks "HI" in Morse on the PTT line(s) when a Winkey host opens the connection
|[OPTION_BLINK_HI_ON_PTT](https://github.com/k3ng/k3ng_cw_keyer/wiki/225-Sidetone,-PTT,-and-TX-Key-Lines) | on units that lack a sidetone speaker, blinks "HI" in Morse on the PTT line(s) at boot up, independent of OPTION_DO_NOT_SAY_HI
|OPTION_DISABLE_SERIAL_PORT_CHECKING_WHILE_SENDING_CW | disables the extra mid-element serial port polling done during automatic sending that lets typed input interrupt the character currently being sent; enable this if you experience lockups during automatic sending, at the cost of losing that interruptibility (the option's older name, before a 2019 rename, was OPTION_ENABLE_SERIAL_PORT_CHECKING_WHILE_SENDING_CW_MAY_CAUSE_PROBLEMS - that name no longer has any effect, use this one instead)
|OPTION_REVERSE_BUTTON_ORDER | This is mainly for the DJ0MY NanoKeyer http://nanokeyer.wordpress.com/
|[OPTION_SWAP_BEACON_AND_STRAIGHT_KEY_BOOT_PADDLES](https://github.com/k3ng/k3ng_cw_keyer/wiki/400-Operating-Modes#beacon-mode) | swaps which paddle triggers BEACON vs STRAIGHT key mode when held at power-up/reset (default: left=BEACON, right=STRAIGHT) - for straight keys wired to the left/dit paddle position
|OPTION_FIX_SLOW_CLOCK_AFTER_POWER_CYCLE | AVR only. Works around some ATmega32U4 clone boards (Pro Micro, Leonardo, Micro, etc.) whose bootloader only correctly sets the CPU clock prescaler during an IDE upload, not on a genuine cold power-on - symptom is everything (tone, typed/CLI character pacing, etc.) running uniformly slow until you manually reset the board. Forces the prescaler to full speed at boot; safe to enable even if you don't have this issue, since it's a no-op on a board already running at the correct speed
|[OPTION_PROG_MEM_TRIM_TRAILING_SPACES](https://github.com/k3ng/k3ng_cw_keyer/wiki/320-Feature:-Command-Mode) | trim trailing spaces from memory when programming in command mode
|OPTION_DIT_PADDLE_NO_SEND_ON_MEM_RPT | this makes dit paddle memory interruption a little smoother
|OPTION_MORE_DISPLAY_MSGS | additional optional display messages - comment out to save a small amount of memory
|OPTION_WATCHDOG_TIMER | this enables a four second ATmega48/88/168/328 watchdog timer; use for unattended/remote operation only
|OPTION_MOUSE_MOVEMENT_PADDLE | **experimental** (just fooling around) - mouse movement will act like a paddle
|OPTION_NON_ENGLISH_EXTENSIONS | add support for additional CW characters (i.e. À, Å, Þ, etc.)
|OPTION_KEEP_PTT_KEYED_WHEN_CHARS_BUFFERED | this option keeps PTT high if there are characters buffered from the keyboard, the serial interface, or Winkey
|OPTION_DISPLAY_NON_ENGLISH_EXTENSIONS | LCD display suport for non-English (NO/DK/DE) characters - Courtesy of OZ1JHM
|OPTION_UNKNOWN_CHARACTER_ERROR_TONE | Play a tone when an unknown character is entered, aka you messed up so bad the keyer hasn't a clue :-)
|OPTION_DO_NOT_SAY_HI | does not display 'hi' on the LCD or sound 'hi' with sidetone, when starting
|OPTION_USE_ORIGINAL_VERSION_2_1_PS2KEYBOARD_LIB | 
|[OPTION_PS2_NON_ENGLISH_CHAR_LCD_DISPLAY_SUPPORT](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse) | makes some non-English characters from the PS2 keyboard display correctly in the LCD display (donated by Marcin sp5iou)
|[OPTION_PS2_KEYBOARD_RESET](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse) | reset the PS2 keyboard upon startup with 0xFF (contributed by Bill, W9BEL)
|OPTION_SAVE_MEMORY_NANOKEYER | numerous non-inclusions of code segments in order to save memory so that the compiled code will fit into the available space on a nanoKeyer
|[OPTION_CW_KEYBOARD_CAPSLOCK_BEEP](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse)| 
|[OPTION_CW_KEYBOARD_ITALIAN](https://github.com/k3ng/k3ng_cw_keyer/wiki/340-Feature:-Keyboard-&-Mouse) | 
|OPTION_CW_DECODER_GOERTZEL_AUDIO_DETECTOR| 
|OPTION_INVERT_PADDLE_PIN_LOGIC | paddles are active high rather than the default of active low
|[OPTION_ADVANCED_SPEED_DISPLAY](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display) | enables "nerd" speed visualization on display: wpm, cpm (char per min), duration of dit and dah in milliseconds and ratio (contributed by Giorgio, IZ2XBZ)
|OPTION_PROSIGN_SUPPORT | additional prosign support for paddle and straight key echo on display, CLI, and in memory storage
|OPTION_RUSSIAN_LANGUAGE_SEND_CLI | Russian language CLI sending support (contributed by Павел Бирюков, UA1AQC)