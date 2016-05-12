**NES++ can run on several microcontrollers**, supporting different subsets of functionalities. It can probably be ported to many others with little effort, thanks to the flexibility of the Arduino platform.

If you are not too much into the Arduino world, this variety can be confusing, so here's how to choose the best microcontroller for you:

* First of all, **if you have an Atmel AVR microcontroller handy**, check out below to see if that particular chip is supported and if the features you are interested in are available on it. If so, **use it**!

* **If you have to buy a new chip from scratch** I'd strongly recommend getting an
**Arduino Nano**, since:
  * It is cheap (Unofficial clones are 2-3 EUR straight from China, shipping included!).
  * It has plenty of pins, which means it supports all the features.
  * It has an embedded USB port and serial converter, allowing for easy upgrades (and debugging, in case).

* An **ATtiny84A** (or 44A if you can find it cheaper, even the models without that trailing _A_ will probably work) is also **a good choice**, if you prefer sticking to a single chip, as it has just enough I/O pins and supports all features. The 84A has extra flash memory allowing for possible future upgrades.

* An **ATtiny85** (or 45A or 25A if you can find them cheaper) is perfect if you are only interested in Reset-From-Pad and/or CIC control.

# FIXME: Change MegaDrive++ schematics to NES++

## Supported Targets
If you plan to do firmware updates in the future **it is strongly recommended to mount the chip in a socket**, so that you can easily remove it and reflash it. In-system programming is theoretically possible but has not been tested, so **if you use it, you do so at your own risk**.

### Stand-alone Chips
All diagrams below for ATtiny chips are based on [ATTinyCore](https://github.com/SpenceKonde/ATTinyCore). Probably other cores will work as well, but you might have to adjust pin numbers and #defines, so please stick to ATTinyCore.

Note that **all chips should be installed with a 0.1uf capacitor between Vcc and Ground**, as close to the chip as possible. Where there is more than one Vcc pin, all must have a capacitor. To be honest, I have always omitted this capacitor and never encountered any problems, but YMMV. No other specific hardware is needed.

~~To get the code to fit on the smallest version of the chips (i.e. those with only 2 KB flash) some features are automatically disabled in order to save flash space: support for the RGB led is replaced with that for a single led, which is flashed a number of times according to the newly selected video mode. On ATtiny24 the only-save-video-mode-if-changed feature is disabled as well. This will wear out EEPROM a bit more quickly but it will still take ages ;).~~

In all diagrams below, outer pin number are referred to the physical chip pins, while inner pin numbers are Arduino "logical" pin numbers.

#### ATtiny 25/45/85
ATtinyX5's only support Reset-From-Pad and CIC control.
```
                 ,-----_-----.
                 |1 (5)     8| +5V
    CIC Lock/Key |2   3  2  7| Controller Clock
       Reset Out |3   4  1  6| Reset In
             GND |4      0  5| Controller Data
                 `-----------'
```

#### ATtiny44/84(A)
**On ATtinyX4's all features are supported**.
```
                  ,-----_-----.
              +5V |1        14| GND
     CIC Lock/Key |2   0 10 13| NESRGB Pad 3
          LED Red |3   1  9 12| NESRGB Pad 2
                  |4 (11) 8 11| NESRGB Pad 1
        LED Green |5   2  7 10| Reset Out
          LED Blue|6   3  6  9| Controller Clock
  Controller Data |7   4  5  8| Reset In
                  `-----------'
```

#### ATmega88/168/328
**This is not an officially supported target at the moment**.

Support for the 328@8Mhz in the IDE can be found in the [Optiboot](https://github.com/Optiboot/optiboot) package, for instance.

Note that you **MUST** connect both grounds (pins 8 and 22) and both VCCs (pins 7 and 20).

```
                    ,-----_-----.
                    |1     A5 28|
                    |2   0 A4 27|
                    |3   1 A3 26|
                    |4   2 A2 25| NESRGB Pad 3
            LED Red |5   3 A1 24| NESRGB Pad 2
       CIC Lock/Key |6   4 A0 23| NESRGB Pad 1
                +5V |7        22| GND
                GND |8        21|
                    |9        20| +5V
                    |10    13 19| Controller Clock
          LED Green |11  5 12 18| Reset In
           LED Blue |12  6 11 17| Controller Data
         Single Led |13  7 10 16| GND (Very important!)
          Reset Out |14  8  9 15| Pad Led (Optional)
                    `-----------'
```

### Arduino Boards
**On Arduino boards all features are supported**.

All the boards below are essentially similar with respect to the hardware and software. What changes is basically only the form factor. An Arduino Duemilanove/Uno board is pretty big and, while there is quite a lot of space inside the Mega Drive/Genesis for it to fit, using a Nano or Pro Mini is a better choice. The Nano and Pro Mini are also very similar, the main difference being that the former has an onboard USB connector that makes it easy to load/update the firmware, while the latter requires an external adapter.

**Be careful with the powering of these boards**: All diagrams below assume that power is provided straight to the +5V pin each of these boards has. There are a few reasons why it would be better to power them through the Vin/Raw pin, connecting it straight to power supply input, as all boards have their own voltage regulator.

*All Arduino ASCII-Art in this section courtesy of [BusyDuckMan](http://busyducks.com/ascii-art-arduinos).*

#### Arduino Duemilanove/Uno
```
                    +----[PWR]-------------------| USB |--+
                    |                            +-----+  |
                    |         GND/RST2  [ ][ ]            |
                    |       MOSI2/SCK2  [ ][ ]  A5/SCL[ ] |
                    |          5V/MISO2 [ ][ ]  A4/SDA[ ] |
                    |                             AREF[ ] |
                    |                              GND[ ] |
                    | [ ]N/C                    SCK/13[ ] | (Built-in LED)
                    | [ ]IOREF                 MISO/12[ ] |
                    | [ ]RST                   MOSI/11[X]~| LED Blue
                    | [ ]3V3    +---+               10[X]~| LED Green
                +5V | [X]5v    -| A |-               9[X]~| LED Red
                GND | [X]GND   -| R |-               8[ ] | 
                    | [ ]GND   -| D |-                    |
                    | [ ]Vin   -| U |-               7[ ] |
                    |          -| I |-               6[X]~| Pad Port Pin 9
     Pad Port Pin 1 | [X]A0    -| N |-               5[X]~| Pad Port Pin 6
     Pad Port Pin 2 | [X]A1    -| O |-               4[X] | Pad Port Pin 4
          Reset Out | [X]A2     +---+           INT1/3[X]~| Pad Port Pin 3
           Reset In | [X]A3                     INT0/2[X] | Pad Port Pin 7
 JP3/4 (Video Mode) | [X]A4/SDA  RST SCK MISO     TX>1[ ] |
   JP1/2 (Language) | [X]A5/SCL  [ ] [ ] [ ]      RX<0[ ] |
                    |            [ ] [ ] [ ]              |
                    |  UNO_R3    GND MOSI 5V  ____________/
                    \_______________________/
```

#### Arduino Nano
```
                                 +-----+
                    +------------| USB |------------+
                    |            +-----+            |
     (Built-in LED) | [ ]D13/SCK        MISO/D12[ ] |
                    | [ ]3.3V           MOSI/D11[X]~| LED Blue
                    | [ ]V.ref     ___    SS/D10[X]~| LED Green
     Pad Port Pin 1 | [X]A0       / N \       D9[X]~| LED Red
     Pad Port Pin 2 | [X]A1      /  A  \      D8[ ] |
          Reset Out | [X]A2      \  N  /      D7[ ] |
           Reset In | [X]A3       \_0_/       D6[X]~| Pad Port Pin 9
 JP3/4 (Video Mode) | [X]A4/SDA               D5[X]~| Pad Port Pin 6
   JP1/2 (Language) | [X]A5/SCL               D4[X] | Pad Port Pin 4
                    | [ ]A6              INT1/D3[X]~| Pad Port Pin 3
                    | [ ]A7              INT0/D2[X] | Pad Port Pin 7
                +5V | [X]5V                  GND[X] | GND
                    | [ ]RST                 RST[ ] |
                    | [ ]GND   5V MOSI GND   TX1[ ] |
                    | [ ]Vin   [ ] [ ] [ ]   RX0[ ] |
                    |          [ ] [ ] [ ]          |
                    |          MISO SCK RST         |
                    | NANO-V3                       |
                    +-------------------------------+
```

#### Arduino Pro Mini

Arduino Pro Mini does not have an onboard USB <-> Serial converter, so you will have to use an external one (or ICSP) to program it. That's what the pins on the top are meant for.

Be careful with the position of the A4/A5 pins! You can remap them in the code to pins 7/8 if you prefer. Simply change the lines:
```
#define VIDEOMODE_PIN A4
#define LANGUAGE_PIN A5
```
to:
```
#define VIDEOMODE_PIN 7
#define LANGUAGE_PIN 8
```
Then program as usual.

**WARNING: You MUST use the 5V/16MHz version!**

```
                                  D0   D1   RST
                   GND  GND  VCC  RX   TX   /DTR
                +--------------------------------+
                |  [ ]  [ ]  [ ]  [ ]  [ ]  [ ]  |
                |              FTDI              |
                | [ ]1/TX                 RAW[ ] |    
                | [ ]0/RX                 GND[X] | GND   
                | [ ]RST        SCL/A5[X] RST[ ] | A5 = JP1/2 (Language)
                | [ ]GND        SDA/A4[X] VCC[X] | A4 = JP3/4 (Video Mode), VCC = +5V
 Pad Port Pin 7 | [X]2/INT0    ___         A3[X] | Reset In
 Pad Port Pin 3 |~[X]3/INT1   /   \        A2[X] | Reset Out
 Pad Port Pin 4 | [X]4       /PRO  \       A1[X] | Pad Port Pin 2
 Pad Port Pin 6 |~[X]5       \ MINI/       A0[X] | Pad Port Pin 1
 Pad Port Pin 9 |~[X]6        \___/    SCK/13[ ] | (Built-in LED)
                | [ ]7          A7[ ] MISO/12[ ] |
                | [ ]8          A6[ ] MOSI/11[X]~| LED Blue
        LED Red |~[X]9                  SS/10[X]~| LED Green
                |           [RST-BTN]            |    
                +--------------------------------+  
```