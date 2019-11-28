This feature is invoked from Command Mode.

From Command Mode the character to enter is S and the keyer will enter Alphabet Send practice.

The keyer expects the first character keyed in to be A then B then C ...... through to X Y Z. There are no numbers or punctuation characters expected.

Upon reaching Z then the loop starts again with A.

This continues indefinitely until the Command Mode button is pressed to exit Alphabet Sent Practice.

If the user incorrectly keys in the expected character a low tone 'boop' will sound and you try again. If the character is correct a high tone 'beep' will sound and it then expects the next character in the alphabetic sequence to be entered.

The feature is FEATURE_ALPHABET_SEND_PRACTICE and it needs to be uncommented in the file _keyer_features_and_options.h_

Additionally, it is possible to install two LEDs, one for for 'correct answer' and one for 'wrong answer'. These LEDs will illuminate according to correct or incorrect inputs from the user. Since they require an Arduino pin each, installing these LEDs is probably only feasible on a keyer implemented on the ATMEGA2560 board which has numerous free and available pins.

The pins that these correct/incorrect answer LEDs are connected to is specified in keyer_pin_settings.h and they are listed in -

#ifdef FEATURE_ALPHABET_SEND_PRACTICE

#define correct_answer_led 0

#define wrong_answer_led 0

#endif // FEATURE_ALPHABET_SEND_PRACTICE

If the definition is for pin 0 then the code will ignore them and not attempt to turn them on or off.