### Mill Mode - \@ CLI Command

The name comes from the Navy radioman's "mill" - a typewriter used to copy CW manually while also sending. See [http://www.navy-radio.com/morse-mill.htm](http://www.navy-radio.com/morse-mill.htm) for the historical background.

Mill Mode is a serial CLI *display* convenience for live two-way CW operation over the USB/serial console - it is not a CW training/practice feature (for that, see the separate CW Training Module, CLI command `\k`). What it does is visually separate, in your terminal, text you've typed (and sent as CW) from text decoded from what you key on the paddles, so a live exchange reads like a "mill" copy sheet instead of one undifferentiated stream of characters.

**Enabling at compile time:** Mill Mode is included by default. If you don't want it (for example, to save flash space on a memory-constrained board), uncomment this in your features file:

    #define OPTION_EXCLUDE_MILL_MODE

(It's already excluded by default on several small-memory hardware profiles - NanoKeyer rev B/D, TinyKeyer, YAACWK.)

**Turning it on/off at runtime:** use the CLI command `\@` (backslash, then the `@` character) to toggle Mill Mode on and off. The `\S` status command also reports whether it's currently on.

**Important:** Mill Mode's on/off state does **not** persist across a reboot - it's always reset to off at startup, even though toggling it does mark the configuration as "dirty." You'll need to send `\@` again each session if you want it.

**How it behaves:** Mill Mode cycles between two internal states as you alternate between typing and keying:

* While you're typing at the keyboard, your typed characters are echoed to the terminal and sent as CW normally.
* The first time you key something on the paddles after having typed, the terminal prints a blank-line break, then shows the paddle-keyed character (decoded via the normal paddle echo feature). Further paddle-keyed characters print inline until you go back to typing.
* The first time you type something after having keyed the paddle, the same thing happens in reverse - a blank-line break, then your typed text resumes.

This means **Mill Mode only does something useful if paddle echo is also on** (`\*`, or `cli_paddle_echo_on_at_boot`) - with paddle echo off, only the typed side of the conversation ever appears, and Mill Mode just adds a spacing break the one time it would have shown a paddle-sent character.

If `FEATURE_SD_CARD_SUPPORT` is compiled in, Mill Mode also tags each block with a `TX:` (typed/sent) or `RX:` (paddle-keyed) marker in the SD card log file, so a saved log preserves the same two-way structure you see live in the terminal.
