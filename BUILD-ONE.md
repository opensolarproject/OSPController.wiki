JOIN US, FREE THE SUN!!

# Parts List
- Power Supply: Drok DKP6012 [amazon](https://www.amazon.com/gp/product/B071LGTTRN)
  - _bonus thing: replacement transistors that work great in case you run without a fan and melt one.. like me. [amazon](https://www.amazon.com/gp/product/B00CHTLAIS). You almost certainly won't need them but pro-tip just in case._
- ESP32 like this one on [amazon](https://www.amazon.com/gp/product/B07PP1R8YK) or [direct from drok](https://www.droking.com/power-supply-module-dc10v-75v-to-0-60v-12a-720w-buck-converter-voltage-regulator-cnc-control-module-dc-12v-24v-36v-48v-adapter)
- 80mm CPU Fan.. any cheap thing you've got will do, 5V/12V whatever. [amazon example](https://www.amazon.com/gp/product/B00N1Y50QQ)
- Fan regulator: LM2596 [amazon 5pack](https://www.amazon.com/gp/product/B07KQ6ZFXG)
- Caps & resistors: _Need_ a couple of 1.0 µF (or so). If you don't have any get a variety pack from amazon or aliexpress.
- Wire. Lots of Wire. Get some
- Connectors, probably. XT-60 or Anderson powerpulls or some nylon marine connectors.
- Solar panel(s)
  - some options (TODO)
- Batteries
  - some options (TODO)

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

