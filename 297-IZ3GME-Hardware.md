### IZ3GME Hardware

IZ3GME's fork/build - [https://github.com/iz3gme/k3ng_cw_keyer](https://github.com/iz3gme/k3ng_cw_keyer).

To compile for it, uncomment `HARDWARE_IZ3GME` in `keyer_hardware.h` and edit `keyer_features_and_options_iz3gme.h`, `keyer_pin_settings_iz3gme.h`, and **`keyer_settings_iz3gme.h`** - note that the comment next to `HARDWARE_IZ3GME` in `keyer_hardware.h` itself is out of date and names the generic `keyer_settings.h`; the actual dedicated settings file for this profile is `keyer_settings_iz3gme.h`.

This profile uses an unusual all-analog-pin wiring scheme: paddle_left=A3, paddle_right=A4, a single TX key line on A2 (no PTT at all - every `ptt_tx_*` pin is disabled), potentiometer=A5, buttons on A6, command-mode LED on pin 13, and a 4-bit LCD wired to low digital pins 1, 3, 4, 5, 6, 7. There's no sidetone pin wired by default. This looks like a compact shield-style build for an Uno/Nano where nearly every pin, including most of the analog ones, is pressed into service, and there's no transmitter PTT/switching hardware at all - just a direct key line output plus an LCD.

Enabled features: buttons, command mode, CLI, memories with macros, Winkey 2 emulation (with `OPTION_WINKEY_STRICT_HOST_OPEN` and `OPTION_WINKEY_2_HOST_CLOSE_NO_SERIAL_PORT_RESET`, the latter required for Win-Test to function correctly), the potentiometer, serial help, and a 4-bit LCD. No CW decoder, PS2 keyboard, or rotary encoder.
