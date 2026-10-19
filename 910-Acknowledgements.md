# Hardware, Extensions, User Contributions, Other Support Sources, Etc.

Oscar, DJ0MY, [offers a hardware kit](http://nanokeyer.wordpress.com/nanokeyer-info/), utilizing an Arduino Nano (user supplied).  The kit features a speed potentiometer, opto-isolated TX and PTT outputs, three memory buttons, and a PS2 keyboard connector.  Oscar provided testing, especially for the K1EL Winkey interface protocol emulation, and numerous development ideas.

Dietmar, DL2SBA, [has created some extensions to the hardware](http://dl2sba.com/index.php?option=com_content&view=article&id=131:nanokeyer&catid=15:shack&Itemid=27#english), including button switch banks.

Marc, F6ITU, has created [a Wiki page (En Francais)](http://wiki.electrolab.fr/Projets:Perso:2012:ArduiKeyer) describing the keyer project and plans for an Arduino shield.  There is also an alternate patch PS2 keyboard library for European/French(?) keyboard localization.

Hajos Kontrapunkte [wrote about his experience](http://hajos-kontrapunkte.blogspot.com/2012/04/arduino-k3ng-cw-keyer-and-lcd-shield.html) building the keyer.

Stewart, VA3PID, wrote an article about the keyer in the Scarborough Amateur Radio Club newsletter, [Wavelength](http://ve3we.org/wp-content/uploads/2011/10/wavelength201110.pdf).

Owen, VK1OD, has contributed code and [chronicled his Arduino project using this code](http://vk1od.net/module/K3ngKeyer/index.htm).

Gerd, DD4DA, maintains [a port of the keyer code for the AVR Studio 6 IDE](http://sourceforge.net/projects/k3ngkeyer4as6/?source=directory).  Gerd has provided code tips, bug fixes, ideas, and feedback, including several compiler error/warning fixes and a Winkey emulation pin config bug fix.

[Hamshop.cz](http://hamshop.cz/) offers an ATMega328 based keyer kit with the Arduino bootloader that runs this code.

Chris, K4FH, provided testing, ideas, code, and feedback

Chis, W0ANM, provided testing and feedback

Marcin, SP5IOU, provided code, testing, ideas, and feedback, including support for the Maple Mini and generic STM32F103C hardware profiles, a fix for paddle interruption of stacked memories, and help handling non-English characters from a PS2 keyboard on the LCD.

Peter, NI6E, helped identify bugs and test features.  Here’s his discrete component keyer on a breadboard: ![Peter, NI6E's keyer](http://radioartisan.files.wordpress.com/2011/03/arduino-keyer-387.jpg)

Ryan, KC2ZWM, contributed code, including the Alphabet Send Practice feature.

[RemoteQTH](http://remoteqth.com/) offers the [Open Interface](http://remoteqth.com/open-interface.php) which runs this code.

Jim, W2XO, provided code.

Bill, W9BEL, provided testing, code, and bug fixes, including resetting the PS2 keyboard on startup with 0xFF.

Vincenzo, IZ0RUS, provided bug fixes and contributed the HH prosign.

Rob, W7FJ, provided bug fixes.

Giorgio, IZ2XBZ, contributed code and translations, including OPTION_CW_KEYBOARD_ITALIAN, multiple FEATURE_CW_COMPUTER_KEYBOARD updates, FEATURE_DYNAMIC_DAH_TO_DIT_RATIO, and OPTION_ADVANCED_SPEED_DISPLAY.

Tim, KF4BZT, contributed ideas and testing and [wrote this great article](https://kf4bzt.wordpress.com/2015/08/06/arduino-cw-keyer-project/).

Dave, KD7SI, provided a documentation fix.

Hjalmar, OZ1JHM provided OPTION_DISPLAY_NON_ENGLISH_EXTENSIONS code, a Wire.h include fix for FEATURE_LCD1602_N07DH, and [documented his keyer](http://www.skovholm.com/content/cw-keyer-k3ng-and-oz1jhm).

Sverre, LA3ZA, provided additional OPTION_DISPLAY_NON_ENGLISH_EXTENSIONS code work, fixed FEATURE_AMERICAN_MORSE, and has [documented it here](http://la3za.blogspot.no/2014/03/non-english-display-for-k3ng-arduino.html).

Xigco contributed code for FEATURE_LCD1602_N07DH.

Stefan, DL1SMF, fixed a bug with storage of the KN prosign in memory.

Graeme, ZL2APV, contributed new and improved FEATURE_SLEEP code.

Kari, OH6FSG, fixed a compile error.

JG2RZF contributed Winkey emulation bug fixes, including a CTESTWIN issue and 0x1D HSCW support.

Павел Бирюков (Pavel Biryukov), UA1AQC, contributed OPTION_RUSSIAN_LANGUAGE_SEND_CLI and fixed a bug with the \T memory macro.

Josiah Ritchie, KE0BLL, contributed FEATURE_LCD_ADAFRUIT_BACKPACK and has also been one of the most active editors of this wiki itself (dozens of edits, including the Display, Home, and Speed Control pages, and adding the CLI reference image).

Paul, K1XM, suggested a more efficient implementation used in loop_element_lengths(), fixed a contest wordspace bug, completed the manual merge of the HARDWARE_YCCC_SO2R_MINI contribution, and did various compiler warning cleanups.

frye.dale corrected an error in the FEATURE_ROTARY_ENCODER table.

Ivan, IX1FJG, fixed an issue with the configuration in EEPROM colliding with memory slot 0/1.

Martin, OK1RR, integrated the OK1RR TinyKeyer hardware files, helped discover and test a Winkey emulation performance improvement, and contributed the Czech CW training text.

Edgar, KC2UEZ, fixed compilation issues for the Maple Mini board, added keyer_stm32duino.h, and contributed an STM32duino compatibility pull request.

disneysw fixed a command mode bug related to OPTION_WATCHDOG_TIMER and contributed support for the FUNtronics FK-10 hardware.

dfannin contributed FEATURE_SIDETONE_SWITCH.

Raimo, DL1HTB, added OPTION_CW_KEYBOARD_GERMAN, fixed a commented-out Keyboard.h include, and contributed OPTION_CMOS_SUPER_KEYER_IAMBIC_B_TIMING_ON_BY_DEFAULT along with other fixes.

WD9DMP contributed numerous fixes and changes over time, including corrections to the CLI help text and a sending_mode error fix in loop_element_lengths().

Jack, W0XR, contributed FEATURE_4x4_KEYPAD and FEATURE_3x4_KEYPAD code.

Karl, LA3FY, contributed the Norwegian CW training text.

Fred, VK2EFL, has been an especially prolific contributor over the years: fixes to keypad asterisk/pound definitions, LCD display improvements in practice modes, factory reset functionality, relocating the sidetone Hz limit, the OPTION_DIRECT_PADDLE_PIN_READS_UNO direct pin read option, display fixes for FunKeyer and I2C displays, custom/personalized startup text, paddle direction parameter changes, correct/wrong-answer practice LEDs, command mode display memory handling, and multiple merged pull requests (including the SOS prosign and a command-mode screen redraw fix). Fred has also been the single most active contributor to this wiki itself, with well over a hundred edits across nearly every page.

Larry, DL6YY, fixed a bug with the \X memory macro not switching to transmitters 4, 5, or 6.

Marc-Andre, VE2EVN, contributed Winkey emulation reporting of rotary encoder speed changes and the O command code.

YU7MW fixed a bug with dit_buffer_off and dah_buffer_off not being initialized.

Glen, N1XF, fixed a typo and a couple of reported GitHub issues.

Larry (Laurent Haas), F6FVY, fixed a bug with automatic sending interruption and contributed to this wiki.

Jeff, N0MII, fixed a compile error involving lcd_string and FunTronics FK-10 LCD pin definitions.

WF3T fixed a CLI bug involving multiple backspaces.

Mek, SQ3RX, fixed a design flaw with ptt_input_pin.

Jim, W5LA, contributed fixes and more accurate timing for FEATURE_FARNSWORTH.

Max, NG7M, suggested additional serial port checking while sending automatic CW so typed input can better interrupt sending.

Federico Pietro Briata, IZ1GLG, contributed the HARDWARE_YAACWK hardware profile.

Wolf, DK7OB, improved potentiometer noise immunity and fixed a non-optimal potentiometer speed change comparison.

Dariusz, SP2MKI, fixed K1EL Winkey emulation bugs involving the PTT Hang Time value and interaction with the dead operator watchdog.

Rich fixed a command mode bug with the K command in ultimatic mode.

Dave, G8PGO, fixed a bug with switching between CLI and Winkey at startup using the command button, and separately designed his own Mega2560 shield for the MegaKeyer hardware profile, used for a club build project (about 15 built).

Joshua Wood, W0ODJ (woodjrx), contributed the HARDWARE_K5BCQ hardware profile, including designing a Mega shield and a 3D-printed base for it.

federicobriata contributed to YAACWK development and a pull request adding FEATURE_COMMAND_LINE_INTERFACE_ON_SECONDARY_PORT.

W6IPA contributed the HARDWARE_MEGAKEYER hardware profile, generic PCF8574-based I2C display support, potentiometer_enable_pin, an analog button function refactor and related fixes, an option to disable ultimatic mode to save space, and numerous other merged pull requests.

OK1CDJ contributed the HARDWARE_OPENCWKEYER_MK2 hardware profile.

Bob, N6TV, fixed a Winkey emulation prosign lockup issue with Win-Test and issues with paddle echo.

rificity fixed the NanoKeyer pin settings files to include potentiometer_enable_pin.

Bob, WO6W, fixed an issue with OPTION_BLINK_HI_ON_PTT.

IZ3GME contributed PIC32 Pinguino hardware support.

Robert Campbell, KG6HUM, contributed to using a speed input device (encoder or potentiometer) to change the command mode speed, and submitted a pull request for rotary encoder command-mode speed control.

SP9RQA reported and helped resolve a GitHub issue.

Daniele, IU5HKX, fixed a case-sensitive include.

Ben, git1k2, contributed FK-11 hardware support.

Drew, N7DA, fixed a K1EL Winkeyer emulation bug with canceling a buffered speed command.

Bill, K1GQ, fixed a K1EL Winkeyer emulation bug with the PINCONFIG bit 0 and contributed OPTION_WINKEY_PINCONFIG_PTT_CONTROLS_PTT_HOLD.

K1GC and JH5GHM contributed a fix for a YCCC SO2R Mini issue.

7m4mon fixed an ambiguous noTone() overload error, contributed STM32F1 board support, and fixed a command button issue on ARDUINO_GENERIC_STM32F103C.

Nigel, M0NDE, fixed a compilation error when an LCD display is enabled without FEATURE_MEMORIES.

Phil, M0VSE, contributed support for FlashAsEEPROM.

SV5FRI fixed a bug with the interaction between \] and \U.

Mark, WH7W, added the [ character as the AS prosign.

Costin Stroie contributed configurable sidetone line states and support for using the NewTone library (by Tim Eckel).

devcpu fixed the Extended CLI commands to work with linefeed-only line terminations.

Gary, AF8A, contributed a fix for memories not halting after a paddle press.

Ron, KO4RON (FrugalGuy), contributed a merged pull request.

Jindřich Vavruška contributed a conditional section for LGT8FX8P EEPROM handling.

billyf contributed support for an I2C 1602 LCD with backlight using the TwiLiquidCrystal library.

F5MDY contributed OLED SSD1306 display support.

ON6ZQ contributed definable startup text (HI_TEXT).

SM3GSJ, Roger, fixed a FEATURE_INTERNET_LINK lockup related to initialization order.

swalberg reported and helped fix several issues.

Piotr, SP2BPD, contributed the Polish CW training text (OPTION_WORDSWORTH_POLISH) and straight key capability for CW training.

Barry Hansen contributed wiki documentation on using flash memory as EEPROM.

Kevin, of Somerled Design, did extensive wiki editing in 2017-2018, including substantial work on the Features and Options, Build: Configuring Your Keyer, and Speed Control pages.

Cees v.d.Laan, PA3CVI, wrote the Dutch manual (and its English translation, both linked from the Home page) and designed a PCB for the Mega2560-based K5BCQ hardware profile.

Frank Waarsenburg wrote an article about the keyer project for the radioartisan Groups.io group.

OK1MLG reported and diagnosed a Winkey emulation bug (GitHub #164) where the TX_CHANGE command (1D xx) failed to switch the active transmitter, and suggested the fix.

The following are among the many long-time members of the [radioartisan Groups.io group](https://groups.io/g/radioartisan) - the support community for this and K3NG's other Arduino ham radio projects - who have provided years of testing, troubleshooting help to other users, feedback, and general support: Fred Lodden (VK2WS), Steve (VE3RX), Robbert J. van Herksen, Joe Street, Jeff Logullo (N0MII), Sandy T, Perry Ogletree (K4PWO), Eric Christian, Spence (M0STO), Randon Loeb, Erick Schumacher, Bent Andersen, Adam (VK4GHZ), Andy Kunik, Gerhard Wesser, Bill Layer, Franck Dubuis, Terry Gaff, Robert Stephen, Moonbouncer (ON4BCB), Oguzhan Kayhan, Bill (K9HZ), Mark Elliot, Jeff (AC0C), OK4RM, James Durham, Lizeth Norman, David Quental, Tom (DF7TV), Jean-Pierre Behiels, LA1RMA, and Eric.

_**If you contributed and I’ve failed to list you above, please email me!**_

I would like to give **special thanks** to the staff of an unnamed popular contest logging program for refusing to provide any help in implementing a certain feature and prompting me to create a better technical solution with others who were willing to help.
