JOIN US, FREE THE SUN!!

# Parts List
| Thing | ~Price | Links | Notes |
| --- | --- | --- | --- |
| Power Supply | $22-30 | [amazon](https://www.amazon.com/gp/product/B071LGTTRN) or [direct from drok](https://www.droking.com/power-supply-module-dc10v-75v-to-0-60v-12a-720w-buck-converter-voltage-regulator-cnc-control-module-dc-12v-24v-36v-48v-adapter) | The Drok DKP6012 |
| ESP32 | $8 | [amazon](https://www.amazon.com/gp/product/B07PP1R8YK) | (almost any esp32 will work) |
| 80mm CPU Fan | $2-$8 | [amazon example](https://www.amazon.com/gp/product/B00N1Y50QQ) | any cheap thing you've got will do, 5V/12V whatever |
| Fan regulator | $2-$8 | [amazon 5pack](https://www.amazon.com/gp/product/B07KQ6ZFXG) | the LM2596 |
| Caps & resistors | $0.02-$8 |  | _Need_ a couple of 1.0 µF (or so) Capacitors and common 1-100k resistors (depending on your input voltage). If you don't have any get a variety pack from amazon or aliexpress. |
| Wire. | $2-$10 |  | Lots of Wire. Long stuff to get to your panel: Speaker wire works great. |
| Connectors | $5? |  | XT-60 or Anderson powerpulls or some nylon marine connectors. |
| Solar panel(s) | | (TODO) |
| Batteries | | (TODO) |

  - _bonus thing: replacement transistors that work great in case you run without a fan and melt one.. like me. [amazon](https://www.amazon.com/gp/product/B00CHTLAIS). You almost certainly won't need them but pro-tip just in case._

# Building it
## Setting up the PSU
* Print a case. The Drok PSU is awfully exposed.. so I designed a case.
   * Here's my [thingiverse design](https://www.thingiverse.com/thing:3778560). Prints in \~1.5h without supports.
* Setting up the enable-pin. 
   * The Drok's silly little fan isn't nearly enough when running 300W dropping 72V down to 24 (what I do).. it will melt it's main switching MOSFET within the hour (I've done this many times, see the replacement part note above).
   * The included mini fan only kicks-in over \~3A– the MOSFET melts down far before that when using high input voltages.
   * Instead we'll use a 80mm computer fan powered by a super cheap LM2596 regulator board with the *ENABLE* pin connected to the Drok's output-enabled pin. Now the big, quiet, 80mm fan will come on whenever the Drok's output is enabled.. it's perfect.
   * [![wiring](https://i.imgur.com/lXfQJAFt.jpg)](/opensolarproject/FreeTheSun/wiki/images/psufan_enabled.jpeg) [![wiring](https://i.imgur.com/NIxKUIZt.jpg)](/opensolarproject/FreeTheSun/wiki/images/psufan_side.jpeg)
   * On the LM2596: Desolder the furthest-right pin while gently bending it up with a small screwdriver or knife. Solder a wire from that to:
   * The Drok's pin on the bottom right next to the 'R032' jumper. See the photo.
* Wiring in the fan
   * First power-up the LM2596 and get the output voltage set to 12V (the fan's needed voltage) with the little blue screw-potentiometer. I find they usually need to be turned counterclockwise ~4 times.
   * Solder the fan wires or make a connector to the output of the LM2596.
   * Solder a small length of wire from the LM2596's input and strip the other ends, you'll be bolting them down with the battery output terminals.
- Solder headers going down (away from the direction the display faces) for the Drok's UART. They're on the right of the display and labeled *T G R V*
   * Important: that V-pin is 5V but has very little capacity. Don't use this to power your ESP32.. I destroyed a Drok and an esp32 trying that 😖.

* Soldering in the UART pins
### Setting up the ESP
- Solder headers to GND, pin 36 (involt read pin), and pin 16 & 17 (tx/rx)
- Adding capacitors
   * [![wiring](https://i.imgur.com/UwrgER1t.jpg)](/opensolarproject/FreeTheSun/wiki/images/esp-caps.jpg)
   * Two caps are needed on the back side of the ESP board. One from ground to pin 36 (involt) and one from GND to 17 (rx)
- Voltage divider: I used a 3.3kΩ and 100kΩ resistor to make a voltage divider to drop the 84V input down to within 3.3 for the ESP. You'll need to do the same for yours.
- Flash firmware, setup wifi, setup mqtt see: software setup page

