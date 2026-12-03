# mLRS Documentation: Binding #

([back to main page](../README.md))

For a Tx module and a receiver to be able to connect to each other, some parameters (the common parameters) need to be set to equal values in both the Tx module and the receiver. For an arbitrary receiver this can be achieved by binding.

Both the Tx module and the receiver will need to be put into bind mode, there are multiple ways to do this:

- For the Tx module you have four options: 
    1. Press the bind button (for ca. 4 seconds) on the Tx module.
    2. Enter bind mode via the mLRS Lua script.
    3. If available, enter bind mode via the OLED display.
    4. Enter bind mode via the 'bind' CLI command.
- For the receiver you have two options:
    1. Press the bind button (for ca. 4 seconds) on the receiver.
    2. Power cycle the receiver quickly 3 times (wait for the LEDs to blink 3 times), the receiver will then enter bind mode on the 4th power up.

The sequence does not matter, i.e., one can first put the receiver into bind mode and then set the Tx module into bind mode or vice-versa.

When in bind mode, the green and red LEDs will blink alternatively with ca 2.5 Hz.

When a receiver is bound and connected to a Tx module, the common parameters as well as all other parameters can be changed and stored permanently by issuing a store command either via the mLRS Lua script (Save button), the OLED display if available (STORE option), or the CLI (pstore; command).

> [!TIP]
> When flashing mLRS to new hardware or after performing a factory reset (e.g. by a full chip erase) the Tx module and receiver should usually connect immediately as they will be bound already (i.e. both have the default bind phrase of 'mlrs.0', default mode and default frequency band).

> [!NOTE]
The settings in the Tx module determine the binding parameters. During binding, the receiver cycles through its options, whereas the Tx module does not. This means that if the Tx module is configured with parameters that the receiver cannot support, the Tx module and receiver will not bind, even if they could bind with a different Tx module configuration. For example, consider a Tx module that supports both the 2.4 GHz and 900 MHz bands, but a receiver that supports only 900 MHz. If the Tx module is configured to use 2.4 GHz, the Tx module and receiver will not bind. To bind successfully, the Tx module must be configured to use the 900 MHz band. In the opposite case, however, where the Tx module supports only the 900 MHz band and the receiver supports both 2.4 GHz and 900 MHz, the Tx module and receiver will bind successfully because the receiver scans through its options and eventually finds the 900 MHz band used by the Tx module.

The following video shows the various LED blink pattern: 

[![mLRS: LED Blink Patterns](https://img.youtube.com/vi/M_49QP8oxBk/0.jpg)](https://www.youtube.com/watch?v=M_49QP8oxBk "mLRS: LED Blink Patterns")