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
### Setting up the PSU
- Printing a case
- Wiring in the fan
- Setting up the enable-pin
- Soldering in the UART pins

### Setting up the ESP
- Soldering in some pins
- Adding capacitors
- Voltage divider
- Flash firmware, setup wifi, setup mqtt see: software setup page

