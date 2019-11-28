
This feature can be invoked from the CLI or from the Command Mode.

From Command Mode the character to enter is U and the keyer will enter 5 character echo practice

Randomly generated characters are sent to the user and as a response the user is expected to key them back. It initially begins with one character, and if that is echoed correctly then the first character plus an additional random character are sent, and if those are correctly echoed three characters are sent etc. until the maximum number of five characters is sent and echoed back to the keyer. 

After five characters are successfully echoed back, it resets and begins with a single new character and the cycle repeats. It continues indefinitely or until the user presses the Command Mode button to exit this practice mode.

If there is an error with any of the characters echoed then the keyer will send them again and the user can try again.

Only alphabetic characters are used and there are no numbers or punctuation characters.

The feature is FEATURE_COMMAND_MODE_PROGRESSIVE_5_CHAR_ECHO_PRACTICE and it needs to be uncommented in the file _keyer_features_and_options.h_

Additionally, it is possible to install two LEDs, one for for 'correct answer' and one for 'wrong answer'. These LEDs will illuminate according to correct or incorrect responses from the user. Since they require an Arduino pin each, installing these LEDs is probably only feasible on a keyer implemented on the ATMEGA2560 board which has numerous free and available pins.

The pins that these correct/incorrect answer LEDs are connected to is specified in _keyer_pin_settings.h_ and they are listed in -
#ifdef FEATURE_ALPHABET_SEND_PRACTICE
  #define correct_answer_led               0
  #define wrong_answer_led                 0
#endif                                                 // FEATURE_ALPHABET_SEND_PRACTICE

If the definition is for pin 0 then the code will ignore them and not attempt to set them on or off.
