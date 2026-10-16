If you would like to contribute to this project, but can't or don't want to write code, there are plenty of opportunities to contribute by writing or updating documentation here in this wiki.  This task is just as important as is writing coding and quality contributions to the wiki are much appreciated.  Here is what is currently on the documentation TODO list:

Update for recently added features and options: **(done)**

* ~~FEATURE_LCD_8BIT~~ - documented on [330-Feature:-Display](https://github.com/k3ng/k3ng_cw_keyer/wiki/330-Feature:-Display)
* ~~OPTION_DIRECT_PADDLE_PIN_READS_*~~ - [396-Direct-Paddle-Pin-Reads](https://github.com/k3ng/k3ng_cw_keyer/wiki/396-Direct-Paddle-Pin-Reads---Uno-Nano-Mega2560) was already accurate; added a gotcha note about mutual exclusivity with other direct-read/invert options
* ~~OPTION_ENABLE_SERIAL_PORT_CHECKING_WHILE_SENDING_CW_MAY_CAUSE_PROBLEMS~~ - this option was renamed years ago; documented the current option, `OPTION_DISABLE_SERIAL_PORT_CHECKING_WHILE_SENDING_CW`, on [900-Features-and-Options](https://github.com/k3ng/k3ng_cw_keyer/wiki/900-Features-and-Options)
* ~~OPTION_BLINK_HI_ON_PTT~~ - documented on [225-Sidetone,-PTT,-and-TX-Key-Lines](https://github.com/k3ng/k3ng_cw_keyer/wiki/225-Sidetone,-PTT,-and-TX-Key-Lines)
* ~~potentiometer_enable_pin~~ - documented on [360-Feature:-Speed-Control](https://github.com/k3ng/k3ng_cw_keyer/wiki/360-Feature:-Speed-Control)

Update Hardware Profiles Documentation for recently added profiles: **(done)**

* ~~HARDWARE_MORTTY~~, ~~HARDWARE_MORTTY_REGULAR~~, ~~HARDWARE_MORTTY_REGULAR_WITH_POTENTIOMETER~~, ~~HARDWARE_MORTTY_SO2R~~, ~~HARDWARE_MORTTY_SO2R_WITH_POTENTIOMETER~~ - all covered together on [291-Mortty-Family-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/291-Mortty-Family-Hardware) (they're nearly identical)
* ~~HARDWARE_YAACWK~~ - [292-YAACWK-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/292-YAACWK-Hardware)
* ~~HARDWARE_K5BCQ~~ - [293-K5BCQ-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/293-K5BCQ-Hardware)
* ~~HARDWARE_MEGAKEYER~~ - [294-MegaKeyer-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/294-MegaKeyer-Hardware)
* ~~HARDWARE_OPENCWKEYER_MK2~~ - [296-OpenCWKeyer-MK2-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/296-OpenCWKeyer-MK2-Hardware)
* ~~HARDWARE_IZ3GME~~ - [297-IZ3GME-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/297-IZ3GME-Hardware)
* ~~HARDWARE_YCCC_SO2R_MINI~~ - [298-YCCC-SO2R-Mini-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/298-YCCC-SO2R-Mini-Hardware)
* ~~HARDWARE_GENERIC_STM32F103C~~ - [299-Generic-STM32F103C-(Blue-Pill)-Hardware](https://github.com/k3ng/k3ng_cw_keyer/wiki/299-Generic-STM32F103C-(Blue-Pill)-Hardware)

Additional information?

* ~~835 Extended CLI Commands - May be OK and up to date~~ - **it wasn't quite** - the page had two inconsistent command lists (now reconciled to show all 15 extended commands) and a stale duplicate `\;` entry (removed). Fixed.

* ~~840 Mill Mode - need to outline operation~~ - done, see [840-Mill-Mode](https://github.com/k3ng/k3ng_cw_keyer/wiki/840-Mill-Mode) (also fixed a `/@` → `\@` typo)

* ~~910 Acknowledgements~~ - mined every contributor name/callsign out of the code's own "Recent Update History" changelog comments (close to 70 new entries, plus enriched 6 existing entries with additional specifics), mined this wiki's own git commit history for wiki-specific contributors (Barry Hansen, Kevin of Somerled Design, plus enrichments), and finally mined an exported mbox of the full radioartisan Groups.io history (20,346 messages) once the user provided it, since the live group wasn't reachable by web tools. The mbox pass: filtered to the ~8,200 messages that actually mention keyer-related terms (the group also covers K3NG's rotator controller and other projects), scanned for specific-contribution phrases ("pull request", "pcb design", "wiki page", etc.) to find/corroborate individual contributions (added Cees PA3CVI and Frank Waarsenburg, enriched Joshua Wood/W0ODJ, Dave G8PGO, and Robert Campbell/KG6HUM with fuller detail), and added a consolidated list of ~30 other long-time group members by message-count threshold who provided sustained testing/support/discussion without one single attributable patch. See [910-Acknowledgements](https://github.com/k3ng/k3ng_cw_keyer/wiki/910-Acknowledgements). This was a systematic best-effort pass (frequency + targeted keyword matching across a feasible subset), not a literal read of all 20,346 messages.
