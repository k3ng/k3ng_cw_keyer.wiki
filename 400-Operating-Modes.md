### Beacon Mode

In order to have the keyer go directly into beacon mode at power up or reset and stay in beacon mode, simply ground pin 2 (the left/dit paddle pin by default). This is useful for keyers that are dedicated to beacon or fox service. If `OPTION_SWAP_BEACON_AND_STRAIGHT_KEY_BOOT_PADDLES` is enabled, this instead requires grounding the right/dah paddle pin - see [Straight Key Support](#straight-key-support) below.

### Iambic Modes

To switch to Iambic A mode, use the A command in command mode or \a in the command line interface.

To switch to Iambic B mode, use the B command in command mode or \b in the command line interface.

(An explanation of Iambic A and B can be found [here](http://wb9kzy.com/modeab.pdf).)

### Single Paddle Key Support

To use the keyer in single paddle mode, when in Command Mode enter a C, or from the Commnad Line Interface enter \c.

### Straight Key Support

There are two ways to use a straight key with the keyer:

Go directly into straight key mode by holding down the right (dah) paddle when powering up or power resetting. This places the keyer into straight key "pass through" mode with the dit paddle pin as the straight key contact and it is exclusively in straight key mode with very limited functionality. 
Note: If OPTION_SAVE_MEMORY_NANOKEYER is enabled then it is not possible to go into this basic straight key mode by holding down the right (dah) paddle.

If your straight key is wired to the left (dit) paddle position instead, enable `OPTION_SWAP_BEACON_AND_STRAIGHT_KEY_BOOT_PADDLES` in your `keyer_features_and_options*.h` file - this swaps the two power-up gestures, so holding the left paddle enters straight key mode and holding the right paddle enters beacon mode. (See [Beacon Mode](#beacon-mode) above.)

Alternatively, activate FEATURE_STRAIGHT_KEY in features_and_options.h and define pin_straight_key in keyer_pin_settings.h . Grounding the pin with a straight key will give you straight key operation in parallel with paddle operation and still give you access to the all the normal keyer functionality. (The straight key does not work in command mode, however it can be used to program memories when used with FEATURE_STRAIGHT_KEY.)

### Bug Mode

Bug mode emulates an old mechanical "bug" key: the dah paddle becomes a manual, straight-key-style hold (you key each dah by hand), while the dit paddle keeps sending automatic, timed dits the normal iambic way for as long as you hold it.

To go into bug mode, use the command mode G command or the command line \g command. Like the other keyer modes, this setting is saved and persists across power cycles. To switch back to a fully-automatic iambic mode, use \a (Iambic A) or \b (Iambic B) - see [Iambic Modes](#iambic-modes) above.

### Ultimatic Mode

To go into Ultimatic mode, use the command mode D command or the command line \d command.

### CMOS Super Keyer Timing

This is enabled by uncommenting this line in keyer_features_and_options.h:

    #define FEATURE_CMOS_SUPER_KEYER_IAMBIC_B_TIMING

And the default timing setting can be set in keyer_settings.h:

    #define default_cmos_super_keyer_iambic_b_timing_percent 33

CMOS Super Keyer Timing applies only to Iambic B mode.  Setting the timing percent to 0 (zero) is essentially pure Iambic B and 100 is pure Iambic A.  This function can be turned on and off at runtime using the command line interface \& command, and the timing percentage can be set using the \% command.  Settings for this are stored in nonvolatile memory.

### Paddle Reverse

The command mode N command switches the left and right paddles.  The equivalent function in the CLI is \n and using the PS2 or USB keyboard it’s CTRL-N.