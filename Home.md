# So you've got a Carduino...

I probably wanted to impress you, which obviously worked. You are, after all reading this page now so I've got your full attention.

_But what is this thing?_

The "Carduino" is a business card of [Gergely Takács](http://www.gergelytakacs.com), that also doubles as a microcontroller prototyping board. In other words, the Carduino is essentially a miniature computer with some assembly required. To use it in its latter function, you will need to populate it with electronic components and this guide is designed to help you with that. After assembly the Carduino can be programmed easily with any computer using the [Arduino IDE](https://www.arduino.cc/en/Main/Software), since it is compatible with the [Arduino Nano](https://store.arduino.cc/arduino-nano) single board computer. 

Microcontrollers, such as the one meant for the Carduino are ubiquitous in our modern world. They are cheap single-chip computers governing everything from washing machines to engine control. A microcontroller board such as this can be a basis of many amazing projects, ranging from robotic arms, experimental medical devices to help the blind and to... erm... [fart controlled TV remotes](https://www.instructables.com/id/Fart-Operated-Random-Channel-TV-Remote/).

# Let's complete the Carduino!

The first order of business is to determine the version of the Carduino, that is printed on the PCB.

# Complete the hardware





## First plug in
![Connecting](pics/usbsearch.png)
![Connecting](pics/usbinstall.png)
![Connecting](pics/usbsuccess.png)
![Connecting](pics/usbready.png)

## Burning the Arduino Bootloader

### Atmel Studio 7

This tutorial helps you to burn the Arduino bootloader for the "Carduino" using an in-circuit programmer and Atmel Studio. 

First, you must open the device programming tool by pressing Ctrl+Shift+P or by clicking the button that looks like an integrated circuit hit by a lightning bolt:
![Programming Button](pics/progbutton.png)

Select your programming tool in the Tool drop-down menu, then select the ATmega328P microcontroller from the Device menu and finally, select ISP from the Interface menu. After clicking apply, the connection to the microcontroller is configured. If you click the Read button next to Device signature, a hexadecimal sequence should appear. This means that the connection from your computer via the programmer to the microchip is established.
![Connecting](pics/connect.png)

![Connecting](pics/flashing.png)

![Connecting](pics/fuses.png)
EXTENDED 0x05
HIGH 0xDA
LOW 0xE0

![Connecting](pics/locks.png)
Lock: 0x0F

![Connecting](pics/warnings.png)



Verify registers ... OK

# Using Your Carduino


