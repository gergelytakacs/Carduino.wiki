# Change log

## R1 
* Initial release. Limited distribution of ~10 pcs. Hardware is not functional, see R2 for explanation.

## R2 
* The crystal oscillator X1 was missing its ground connection on PIN2, this has been added.
* The ATmega328 RX and TX pins were mistakenly connected to the RX and TX pins of the FTDI232R chip (RX->RX, TX->TX) instead of crossing them. This has been now corrected.
* The physical board size was changed from the Western Europe standard business card cut size of 85x55 mm to the US standard 89x51 mm.
* Components were slightly re-arranged.
* Contact information added to the back.