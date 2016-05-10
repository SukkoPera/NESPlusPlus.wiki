**NES++ can run on several microcontrollers**, supporting different subsets of functionalities. It can probably be ported to many others with little effort, thanks to the flexibility of the Arduino platform.

If you are not too much into the Arduino world, this variety can be confusing, so here's how to choose the best microcontroller for you:

* First of all, **if you have an Atmel AVR microcontroller handy**, check out below to see if that particular chip is supported and if the features you are interested in are available on it. If so, **use it**!

* **If you have to buy a new chip from scratch** I'd strongly recommend getting an
**Arduino Nano**, since:
  * It is cheap (Unofficial clones are 2-3 EUR straight from China, shipping included!).
  * It has plenty of pins, which means it supports all the features.
  * It has an embedded USB port and serial converter, allowing for easy upgrades (and debugging, in case).

* An **ATtiny84** is also **a good choice**, if you prefer sticking to a single chip,
as it has just enough I/O pins and supports all features.

## Supported Microcontrollers
All diagrams below for ATtiny chips are based on [ATTinyCore](https://github.com/SpenceKonde/ATTinyCore). Probably other cores will work as well, but you might have to adjust pin numbers and *#defines*, so please stick to ATTinyCore.

**NOTE:** In all diagrams, outer pin number are referred to the physical chips, while inner pin numbers are Arduino pin numbers.

# FIXME: Change MegaDrive++ schematics to NES++

### ATtiny 25/45/85
ATtinyX5 only supports Reset-From-Pad.
```
                 ,-----_-----.
                 |1 (5)     8| +5V
        Reset In |2   3  2  7| Pad Port Pin 7
       Reset Out |3   4  1  6| Pad Port Pin 9
             GND |4      0  5| Pad Port Pin 6
                 `-----------'
```

### ATtiny24/44/84(A)
**On ATtinyX4 most features are supported**. The only exception is that **RIGHT and LEFT cannot be used**, so we resort to using UP and DOWN to cycle through the available modes.

The connection layout is derived from that of the Seb/D4s mod, so that **if you already have a properly-wired socket in you console, you will just need to add a few wires** and replace the chip to get the new features. The wires to be added are all those coming from the controller pad port.
```
                  ,-----_-----.
              +5V |1        14| GND
   Pad Port Pin 1 |2   0 10 13| Reset In
   Pad Port Pin 2 |3   1  9 12| Pad Port Pin 6
                  |4 (11) 8 11| Pad Port Pin 9
          LED Red |5   2  7 10| JP1/2 (Language)
        LED Green |6   3  6  9| JP3/4 (Video Mode)
   Pad Port Pin 7 |7   4  5  8| Reset Out
                  `-----------'
```

### Full Arduino Board
**On a full Arduino board all features are supported**.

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
(Arduino ASCII-Art pinout courtesy of [BusyDuckMan](http://busyducks.com/ascii-art-arduinos))


                    ,-----_-----.
                    |1     A5 28| JP1/2 (Language)
                    |2   0 A4 27| JP3/4 (Video Mode)
                    |3   1 A3 26| Reset In
     Pad Port Pin 7 |4   2 A2 25| Reset Out
     Pad Port Pin 3 |5   3 A1 24| Pad Port Pin 2
     Pad Port Pin 4 |6   4 A0 23| Pad Port Pin 1
                +5V |7        22| GND
                GND |8        21| +5V
                    |9        20| +5V
                    |10    13 19| (Built-in LED)
     Pad Port Pin 6 |11  5 12 18|
     Pad Port Pin 9 |12  6 11 17| LED Blue
                    |13  7 10 16| LED Green
                    |14  8  9 15| LED Red
                    `-----------'
```