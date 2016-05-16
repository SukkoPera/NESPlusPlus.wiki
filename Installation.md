To interface NES++ with your NES, you will need to solder a few wires. The actual set or wires depends on the desired functionality, so they are listed here in different groups:

## Reset-From-Pad / In-Game-Reset / IGR

TBD

## NESRGB Palette Control
```
/*******************************************************************************
 * WARNING - ACHTUNG - ATTENZIONE - ATTENTION - ATENCION - WAARSCHUWING - UWAGA!
 *******************************************************************************/
```

**Please BE CAREFUL here, as you risk DESTROYING YOUR NESRGB! Only proceed if you understand what you are doing!**

The NES works at 5V, so our chip must work at that voltage to read its signals, while the Altera FPGA on the NESRGB uses 3.3V, so we must do some kind of level shifting.

The safe choice is to put in place proper level shifting. We can keep our chip running at 5V and just shift down the three lines going to the NESRGB. Some possibilities:
- [SparkFun Logic Level Converter](https://www.sparkfun.com/products/12009): This has 4 channels for a very affordable price, so it's the recommended choice if you are not too practical with electronics. There are also similar boards made in china for a fraction of that price. Wiring is simple:
  - Lines coming from the chip go to HV1/HV2/HV3
  - The corresponding LV1/LV2/LV3 lines go to the NESRGB pads
  - HV must be connected to +5V
  - LV must be connected to +3.3V (You can take this from the NESRGB board)
  - Finally one of the GND lines must be connected to the NES/NESRGB ground (they are the same)
- 74LVX125 buffer with 5V-tolerant inputs
- CD4504BE CMOS-to-CMOS level shifter
- [2 MOSFETs](http://www.hobbytronics.co.uk/mosfet-voltage-level-converter)
- 2-3 series diodes
- 3.3V Zener (BZX55C3V3) + series resistor (220 ohm should be fine)


If you have used one of these solutions, UNCOMMENT the `USE_LEVEL_SHIFTER` #define in the code, but please please please **MAKE SURE THAT NO MORE THAN 3.3V ARE PUT ON THE NESRGB PALETTE INPUTS!**

Experience suggests that the NESRGB has internal pull-ups on the palette pins, so emulating an open-collector output should allow us to interface directly. Basically, to set a pin to 1 we switch the pin to INPUT mode, it will go to high impedance mode and the FPGA will see 3.3V because of its internal pull-up. To set a pin to 0 we switch the pin to OUTPUT mode. The AVR architecture guarantees that the pin will be at the LOW level.

If you want to use this strategy, leave the following #define COMMENTED.
 *
 * See http://forum.arduino.cc/index.php?topic=335689.0

## CIC Control

