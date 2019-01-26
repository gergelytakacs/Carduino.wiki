# So you've got a Carduino...

I probably wanted to impress you, which obviously worked. You are, after all reading this page now so I've got your full attention.

_But what is this thing?_

The "Carduino" is a business card of [Gergely Takács](http://www.gergelytakacs.com), that also doubles as a microcontroller prototyping board. In other words, the Carduino is essentially a miniature computer with some assembly required. To use it in its latter function, you will need to populate it with electronic components and this guide is designed to help you with that. After assembly the Carduino can be programmed easily with any computer using the [Arduino IDE](https://www.arduino.cc/en/Main/Software), since it is compatible with the [Arduino Nano](https://store.arduino.cc/arduino-nano) single board computer. 

Microcontrollers, such as the one meant for the Carduino are ubiquitous in our modern world. They are cheap single-chip computers governing everything from washing machines to engine control. A microcontroller board such as this can be a basis of many amazing projects, ranging from robotic arms, experimental medical devices to help the blind and to... erm... [fart controlled TV remotes](https://www.instructables.com/id/Fart-Operated-Random-Channel-TV-Remote/).

# Let's complete the Carduino!

The first order of business is to determine the version of the Carduino, that is printed on the PCB.

## Complete the hardware



## Completing the Software

### First plug in

After soldering the components it is time to plug your Carduino into the computer for the first time. The LED marked with "ON" (the top one) should light up. If this has not happened, I suggest you go back checking the connections of the components near the power supply circuitry clustered to the right side of the device. Are the USB connector pins soldered properly? Isn't the protection diode backwards?

In case the "ON" LED has lit up the next milestone is setting up the communication with your computer. On a Windows machine the operating system should recognize the FTDI USB-Serial converter chip and begin searching for the correct drivers.

![Connecting](pics/usbsearch.png)

If this is happening, that means that the connection to the FTDI chip itself is correct. Otherwise check the USB connector pins and the FTDI chip itself. This IC is quite densely pitched, it is easy to mis-align the pins on the PCB or bridge them with solder. If the search for the correct drivers has begun, you can check the progress; it should first recognize the FTDI chip, then install it as an USB-Serial interface.

![Connecting](pics/usbinstall.png)

Upon a successful installation, the computer will announce the virtual COM port. The number will likely differ on your own computer, but you should remember - as this will be needed in the Arduino IDE as well...

![Connecting](pics/usbsuccess.png)

After the driver installation is finished, the FTDI chip is ready to be used.

![Connecting](pics/usbready.png)

However, the Carduino is not complete yet, because the 328p does not contain the bootloader.

### Burning the Arduino Bootloader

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

![Connecting](pics/warnings.png)

![Connecting](pics/locks.png)

Lock: 0x0F





Verify registers ... OK

# First use

If all went well, your Carduino is complete. You can use it like any other Arduino device and program it through the Arduino IDE.


