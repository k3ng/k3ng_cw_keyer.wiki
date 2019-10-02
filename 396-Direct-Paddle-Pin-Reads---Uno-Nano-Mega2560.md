This option can be enabled to expedite the time taken to read the paddle pins.
The option works on implementations using a Uno, Nano or ATMEGA2560.

In all cases it is assumed that the pins that the paddles connect to are those listed in the default keyer_pin_settings.h file. Connecting the paddles to other pins will not work since the code specifically assumes that the default pins are in use.

Calls to the function paddle_pin_read() occur in 90 places in the main sketch _k3ng_keyer.ino_. Calls to this function are executed repeatedly in the main _loop()_.

The use of the option is only done inside the function _paddle_pin_read()_ since it was felt that the most benefit was to be gained by making that often called function more efficient.
By default the paddle pins are read using _digitalRead(pin_to_read)_. The issue is that _digitalRead()_ takes more than 100 instructions to complete. With older versions of the IDE this was around 170 instructions but efforts to make this more efficient have led to later versions of the IDE, from 1.8 onwards, taking around 100 instructions.

However all that we need to know is if the pin is high or low. This is most efficiently done by directly examining the processor registers that are connected to the pins.
Using this technique results in code that is only a few instructions long.
The code to do the direct read of the registers uses a macro _bitRead(port. bit)_. In the K#NG keyer code the actual port and bit that is in use is hard coded into these macro calls depending on the processor type.

The benefit of this is smaller code that is faster executing. With all the other functions that are being called in the main _loop()_ it is impossible to quantify what the performance improvement really is, but the resultant code size is smaller by some 340 bytes, and that is real. The reduced code size could permit the inclusion of a feature that might not otherwise fit into a Uno or Nano with their restricted memory sizes.

If the option is not enabled then the code defaults to the former method of using _digitalRead(pin_to_read)_ to determine the state of the pins.
 