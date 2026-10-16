### K5BCQ Hardware

A fully-loaded, Mega2560-class hardware profile. To compile for it, uncomment `HARDWARE_K5BCQ` in `keyer_hardware.h` and edit `keyer_features_and_options_k5bcq.h`, `keyer_pin_settings_k5bcq.h`, and `keyer_settings_k5bcq.h`.

Notable pins: paddle_left=5, paddle_right=4, two independent TX key lines (8, 9) and two independent PTT lines (10, 11) for a two-radio setup, sidetone on pin 31 (with a note in the pin file to change it to pin 12 if you aren't using a Twin-T oscillator), rotary encoder on pins 6/7, 4-bit LCD on pins in the 30s, CW decoder input on A0/A3/23, buttons on A1, and straight-key input on pin 52.

Enabled features: buttons, command mode, CLI, memories with macros, Winkey 2 emulation, beacon mode (with beacon-at-boot), serial help, Hellschreiber (`FEATURE_HELL`), PS2 keyboard, dead-operator watchdog, autospace, Farnsworth timing, 4-bit LCD, CW decoder (Goertzel audio detector), rotary encoder speed control, and alphabet send-practice / progressive-echo-practice command modes.

The settings file customizes the default sidetone frequency (700 Hz vs. the usual 600 Hz) and the number of analog buttons (8 vs. the usual 4) - a heavily customized, feature-rich build, similar in spirit to [YAACWK](https://github.com/k3ng/k3ng_cw_keyer/wiki/292-YAACWK-Hardware) and [MegaKeyer](https://github.com/k3ng/k3ng_cw_keyer/wiki/294-MegaKeyer-Hardware).
