| [Home](Home) | [1:Parts](Step-1%3A-Parts-List) | 2:Hardware | [3:Software](Step-3%3A-Software-Setup) | [4:Data](Step-4%3A-Data-Visualization) | [5:Wiring](Step-5%3A-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

# Building it

## Setting up the PSU
* Print a case. The Drok PSU is awfully exposed.. so I designed a case.
   * Here's my [thingiverse design](https://www.thingiverse.com/thing:3778560). Prints in \~1.5h without supports.
* Setting up the enable-pin. 
   * The Drok's silly little fan isn't nearly enough when running 300W dropping 72V down to 24 (what I do).. it will melt it's main switching MOSFET within the hour (I've done this many times, see the replacement part note above).
   * The included mini fan only kicks-in over \~3A– the MOSFET melts down far before that when using high input voltages.
   * Instead we'll use a 80mm computer fan powered by a super cheap LM2596 regulator board with the *ENABLE* pin connected to the Drok's output-enabled pin. Now the big, quiet, 80mm fan will come on whenever the Drok's output is enabled.. it's perfect.
   * [![wiring](https://i.imgur.com/lXfQJAFt.jpg)](/opensolarproject/OSPController/wiki/images/psufan_enabled.jpeg) [![wiring](https://i.imgur.com/NIxKUIZt.jpg)](/opensolarproject/OSPController/wiki/images/psufan_side.jpeg)
   * On the LM2596: Desolder the furthest-right pin while gently bending it up with a small screwdriver or knife. Solder a wire from that to:
   * The Drok's pin on the bottom right next to the 'R032' jumper. See the photo.
* Wiring in the fan
   * First power-up the LM2596 and get the output voltage set to 12V (the fan's needed voltage) with the little blue screw-potentiometer. I find they usually need to be turned counterclockwise ~4 times.
   * Solder the fan wires or make a connector to the output of the LM2596.
   * Solder a small length of wire from the LM2596's input and strip the other ends, you'll be bolting them down with the battery output terminals.
- Solder headers going down (away from the direction the display faces) for the Drok's UART. They're on the right of the display and labeled *T G R V*
   * Important: that V-pin is 5V but has very little capacity. Don't use this to power your ESP32.. I destroyed a Drok and an esp32 trying that 😖.

### Setting up the ESP
- Solder headers to GND, pin 36 (involt read pin), and pin 16 & 17 (tx/rx)
- Adding capacitors
   * [![wiring](https://i.imgur.com/UwrgER1t.jpg)](/opensolarproject/OSPController/wiki/images/esp-caps.jpg)
   * Two caps are needed on the back side of the ESP board. One from ground to pin 36 (involt) and one from GND to 17 (rx)
- Voltage divider: I used a 3.3kΩ and 100kΩ resistor to make a voltage divider to drop the 84V input down to within 3.3 for the ESP. You'll need to do the same for yours.
- Flash firmware.

The next step is to setup the wifi and setup mqtt database. [Head there now!](Step-3%3A-Software-Setup)
