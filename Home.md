# So you've got a Carduino...

I probably wanted to impress you, which obviously worked... You are, after all reading this page now so I've got your full attention.

_But what is this thing?_

The "Carduino" is a business card of [Gergely Takács](http://www.gergelytakacs.com), that also doubles as a microcontroller prototyping board. In other words, the Carduino is essentially a miniature computer with some assembly required. To use it in its latter function, you will need to populate it with electronic components and this guide is designed to help you with that. After assembly the Carduino can be programmed easily with any computer using the [Arduino IDE](https://www.arduino.cc/en/Main/Software), since it is compatible with the [Arduino Nano](https://store.arduino.cc/arduino-nano) single board computer. 

Microcontrollers, such as the one meant for the Carduino are ubiquitous in our modern world. They are cheap single-chip computers governing everything from washing machines to engine control. A microcontroller board such as this can be a basis of many amazing projects, ranging from robotic arms, experimental medical devices to help the blind and to... erm... [fart controlled TV remotes](https://www.instructables.com/id/Fart-Operated-Random-Channel-TV-Remote/).

# Let's complete the Carduino!

The first order of business is to determine the version of the Carduino, that is printed on the PCB.

## Complete the hardware

To complete the Carduino you will need an assortment of parts and equipment to mount these on the PCB.

### Parts list

Here is the part list for the R2:

### Soldering tips

If you have never tried soldering surface-mount components, I can assure you that the job looks a lot harder than it is in reality. You will need a decent soldering iron, flux, solder and a little bit of experience. Once you get the hang of it, it is surprisingly easy. It is, however, out of the scope of this little tutorial to teach you soldering.

Here are some specific tips to finish the Carduino:
- The hardest component to solder is the USB connector. This particular model has pins that are essentially under the body of the connector and hard to reach with a normal soldering iron tip. I'd suggest you use a sharp and thin tip for this one.
- The second difficult part is the FTDI chip, which is quite finely pitched. If you are used to soldering TQFP package components, this is a harder cookie. Use a sharp tip and wick bridges if necessary.
- The rest of the components are quite easy compared to the previously mentioned USB connector and FTDI chip. Most components are in a hand-finish friendly 0805 package, and the atMega 328p-'s TQFP package should not be a challenge either.
- Equipment-wise, I've used an [ESRA RDS80](https://uk.rs-online.com/web/p/soldering-stations/4628674/) soldering station with a sharp pointy tip and a small flat one. The solder was 60/40 leaded, since it is easier to use. Make sure you have some solder wick, a set of tweezers and, most important of all, flux. Good flux makes wonders, and it contributes more to success than a steady hand or technique. SMD soldering is more about chemistry, than fine-motor skills.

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

There are several tools you can use for flashing the bootloader, both in the hardware and software departments. I will describe the ones I had available and installed, the scope of this tutorial does not allow for a comprehensive overview. 

So, I will assume you have the freely available Atmel Studio installed on your computer, and an in-circuit programmer and debugger (ICSP) like the Atmel Ice. The following screenshots are from Atmel Studio 7 and I've used the aforementioned Atmel Ice programmer.

Connect the six pin ICSP female header to the ICSP male pins on the Carduino. The dimple on the programming header should point upwards to the top of the PCB. Some programmers, such as the Atmel Ice do not provide power to the programmed MCU, thus the Carduino should be connected to the computer for power. If there is a LED indicator for power on the programmer, this should be on by now.

First, you must open the device programming tool by pressing Ctrl+Shift+P or by clicking the button that looks like an integrated circuit hit by a lightning bolt:

![Programming Button](pics/progbutton.png)

Select your programming tool in the Tool drop-down menu, then select the atMega 328P microcontroller from the Device menu and finally, select your ISP from the Interface menu. After clicking apply, the connection to the microcontroller is configured. If you click the Read button next to Device signature, a hexadecimal sequence should appear. This sequence () indicates the particular type of chip. If you have succeeded, that is good news, since it means that the connection from your computer via the programmer to the microchip is established.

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


