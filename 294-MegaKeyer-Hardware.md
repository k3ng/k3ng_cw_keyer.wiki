### MegaKeyer Hardware

MegaKeyer is W6IPA's open-hardware design (CC BY-NC-SA licensed) - project files at [https://github.com/w6ipa/megakeyer](https://github.com/w6ipa/megakeyer).

To compile for it, uncomment `HARDWARE_MEGAKEYER` in `keyer_hardware.h` and edit `keyer_features_and_options_megakeyer.h`, `keyer_pin_settings_megakeyer.h`, and `keyer_settings_megakeyer.h`.

As the name implies it's Mega2560-class. Notable pins: paddle_left=34, paddle_right=32, tx_key_line_1=46, tx_key_line_2=12, ptt_tx_1=40, sidetone=3, PS2 keyboard on pins 16/18, rotary encoder on pins 6/8.

Enabled features: buttons, command mode, CLI, memories with macros, Winkey 2 emulation, beacon mode, serial help, PS2 keyboard, `FEATURE_LCD_HD44780` (a different LCD library choice than the generic 4-bit/8-bit option used by most other profiles), rotary encoder speed control, CMOS Super Keyer Iambic B timing, and alphabet send-practice / progressive-echo-practice. The CW decoder is not enabled (unlike K5BCQ/YAACWK). The settings file sets the initial speed to 20 WPM (vs. 26 WPM default).
