NES++ can run on [[several microcontrollers|Supported Targets]], but if you are not too much into the microcontrollers world, this variety can be confusing, so here's how to choose the best microcontroller for you:

* First of all, **if you have an Atmel AVR microcontroller handy**, check out below to see if that particular chip is supported and if the features you are interested in are available on it. If so, **use it**!

* **If you have to buy a new chip from scratch** I'd strongly recommend getting an
**Arduino Nano**, since:
  * It is cheap (Unofficial clones are 2-3 EUR straight from China, shipping included!).
  * It has plenty of pins, which means it supports all the features.
  * It has an embedded USB port and serial converter, allowing for easy upgrades (and debugging, in case).

* An **ATtiny84A** (or 44A if you can find it cheaper, even the models without the trailing _A_ will probably work) is also **a good choice**, if you prefer sticking to a single chip, as it has just enough I/O pins and supports all features. The 84A has extra flash memory allowing for possible future upgrades.

* An **ATtiny85** (or 45 or 25 if you can find them cheaper) is perfect if you are only interested in Reset-From-Pad and/or CIC control.