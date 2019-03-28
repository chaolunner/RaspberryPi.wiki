You can start to learn about raspberry pi and programming from here.

Raspberry Pi
---

  A small and affordable computer that you can use to learn programming

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pi-plug-in.gif]]

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pi-labelled.png]]

GPIO pins (Electronic components)
---

  One powerful feature of the Raspberry Pi is the row of GPIO pins along the top edge of the board. GPIO stands for General-Purpose Input/Output. These pins are a physical interface between the Raspberry Pi and the outside world. At the simplest level, you can think of them as switches that you can turn on or off (input) or that the Pi can turn on or off (output).

  The GPIO pins allow the Raspberry Pi to control and monitor the outside world by being connected to electronic circuits. The Pi is able to control LEDs, turning them on or off, run motors, and many other things. It’s also able to detect whether a switch has been pressed, the temperature, and light. We refer to this as physical computing.

  There are 40 pins on the Raspberry Pi (26 pins on early models), and they provide various different functions.

  If you have a RasPiO pin label, it can help to identify what each pin is used for. Make sure your pin label is placed with the keyring hole facing the USB ports, pointed outwards.

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/raspio-ports.png]]

  If you don’t have a pin label, then this guide can help you to identify the pin numbers:

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pinout.png]]

  You’ll see pins labelled as 3V3, 5V, GND and GP2, GP3, etc:

  | label | Name | Info |
  | ------ | ------ | ------ |
  | 3V3 | 3.3 volts | Anything connected to these pins will always get 3.3V of power |
  | 5V | 5 volts | Anything connected to these pins will always get 5V of power |
  | GND | ground | Zero volts, used to complete a circuit |
  | GP2 | GPIO pin 2 | These pins are for general-purpose use and can be configured as input or output pins |
  | ID_SC/ID_SD/DNC | Special purpose pins |  |

  **WARNING:** If you follow the instructions, then playing about with the GPIO pins is safe and fun. Randomly plugging wires and power sources into your Pi, however, may destroy it, especially if using the 5V pins. Bad things can also happen if you try to connect things to your Pi that use a lot of power; LEDs are fine, motors are not. If you’re worried about this, then you might want to consider using an add-on board such as the Explorer HAT until you’re confident enough to use the GPIO directly.

A TV or computer screen
---

  To view the Raspbian desktop environment, you will need a screen and a cable to link the screen and the Pi. The screen can be a TV or a computer monitor. If the screen has built-in speakers, the Pi will be able to use these to play sound.

  - **HDMI**

    The Raspberry Pi has a HDMI output port that is compatible with the HDMI port of most modern TVs and computer monitors. Many computer monitors may also have DVI or VGA ports.

    [[https://github.com/chaolunner/RaspberryPi/wiki/images/hdmi-port.png]]

  - **DVI**

    If your screen has a DVI port, you can connect the Pi to it using a HDMI-to-DVI cable.

    [[https://github.com/chaolunner/RaspberryPi/wiki/images/dvi-port.png]]

  - **VGA**

    Some screens only have a VGA port.

    [[https://github.com/chaolunner/RaspberryPi/wiki/images/vga-port.png]]

    To connect your Pi to such a screen, you can use a HDMI-to-VGA adapter.

    [[https://github.com/chaolunner/RaspberryPi/wiki/images/hdmi-vga-adapter.png]]

Mechanical Drawing
---

[Raspberry Pi 3 Model B+ mechanical drawing](https://static.raspberrypi.org/files/product-briefs/Raspberry-Pi-Model-Bplus-Product-Brief.pdf)

Where you can find it: [Official Website](https://www.raspberrypi.org/) -> [Buy a Raspberry Pi](https://www.raspberrypi.org/products/) -> [Raspberry Pi 3 Model B+](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) -> `SPECIFICATIONS` Tab -> [Raspberry Pi 3 Model B+ mechanical drawing](https://static.raspberrypi.org/files/product-briefs/Raspberry-Pi-Model-Bplus-Product-Brief.pdf)
