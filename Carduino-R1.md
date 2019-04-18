# About the first Carduino

Only 10 pcs of Carduino R1 have been made, this was the first and untested version of the "Arduino Nano" business card. Only part of this amount was distributed publicly, thus it is very unlikely that you have been given an R1 Carduino. Unfortunately, the device is not functional due to mistakes made on the PCB. Therefore, you should not attempt to solder components to the PCB. 

# Alterations to make it work

Shall you insist on making the Carduino work, you must do slight alterations to the hardware. First, the oscillator is missing its ground connection, therefore it does not provide any clock signal to the microcontroller.

Second, the TX and RX connections between the microcontroller and the FTDI chip are mixed up. You shall find these, sever the connection on the PCB itself and patch the connections TX to RX and RX to TX, instead of TX-TX and RX-RX as it was erroneously designed on the board.