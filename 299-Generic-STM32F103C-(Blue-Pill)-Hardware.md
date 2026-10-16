### Generic STM32F103C ("Blue Pill") Hardware

Targets the widely-available STM32F103C8T6 "Blue Pill" board - an ARM Cortex-M3, not an AVR chip like the rest of the hardware profiles. Contributed by sp5iou.

To compile for it, uncomment `HARDWARE_GENERIC_STM32F103C` in `keyer_hardware.h` and edit `keyer_features_and_options_generic_STM32F103C.h`, `keyer_pin_settings_generic_STM32F103C.h`, and `keyer_settings_generic_STM32F103C.h`. See [this general guide to using a Blue Pill board with the Arduino IDE](https://www.techshopbd.com/uploads/product_document/STM32bluepillarduinoguide(1).pdf) if you haven't set one up before - it's not specific to this project, but covers the board/toolchain setup.

Because this is an STM32 board, pins are named with STM32 GPIO labels rather than Arduino numbers: paddle_left=PA1, paddle_right=PA0, tx_key_line_1=PC15, ptt_tx_1=PC14, sidetone=PB9, command-mode LED on PC13 (the Blue Pill's onboard LED), 4-bit LCD on PB12-PB15/PA8-PA9, rotary encoder on PB7/PB8. No potentiometer pin is assigned by default.

Enabled features: buttons, command mode, CLI, memories with macros, Winkey 2 emulation, beacon mode, serial help, Hellschreiber, dead-operator watchdog, autospace, Farnsworth timing, 4-bit LCD, rotary encoder speed control, alphabet send-practice, and `FEATURE_QLF` (sloppy-keying practice mode).

A few things are different here because of the STM32's hardware: `default_pot_full_scale_reading` is 4095 (12-bit ADC) instead of AVR's 1023 (10-bit), the analog button count is reduced to 1 ("for keypad only the command button is needed"), and the number of memories is reduced to 10 (with a code comment warning that too many memories can break EEPROM formatting on this platform). The analog-button-threshold logic is shared with the Maple Mini hardware profile, since both are STM32 "Maple"-core boards with 12-bit ADCs.
