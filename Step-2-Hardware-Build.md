| [Home](Home) | [1:Parts](Step-1-Parts-List) | [2:Hardware](Step-2-Hardware-Build) | [3:Software](Step-3-Software-Setup) | [4:Data](Step-4-Data-Visualization) | [5:Wiring](Step-5-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

# Building it

  As [compared](Step-1-Parts-List#new-now-supports-multiple-power-supplies) in the parts list– the project supports different options for DC-DC power supplies. Setup is different for each:


## Setting up the DPS5005 PSU

  | [![dps wiring](images/dps5005-wiring.jpg)](images/dps5005-wiring.jpg) | [![dps connected](images/dps5005-front.jpg)](images/dps5005-front.jpg) |
  | --- | --- |
  | Wiring of the DPS5005 | Front of the DPS connected to an ESP32 |

  - ESP32 GND to DPS's molex pin 1, ground
  - ESP32 GPIO-16(RX) to DPS pin 2
  - ESP32 GPIO-17(TX) to DPS pin 3
  - DO NOT connect _anything_ to DPS pin 4. It can only provide 5V ~50mA, it's an easy way to kill your PSU.

  That's it! Connect in your solar panel (with breaker!) to the in- & in+ screw-terminals. Connect out- out+ to your battery (with breaker!) and go to [3:Software](Step-3-Software-Setup).


## Setting up the Drok PSU

### 1. Wire the Drok serial port
  - Solder headers _going down_ for the Drok's UART. They're on the right of the display and labeled *T G R V*.
  - _Important: The V-pin is 5V but has very little capacity. Don't use this to power your ESP32!! I destroyed a Drok and an esp32 trying that_.😖

  | ![pins closeup](images/drok-pins.jpg) |
  | --- |
  | Pins closeup |

### 2. ESP32 to Drok jumper
  - Plug in a jumper between ESP32 pin GPIO-16(RX) to Drok **T**
  - ESP32 GPIO-17(TX) to Drok **R**
  - ESP32 GND to Drok **G**

  [![pinout highlighted](images/ESP32-WROOM_CP2102_Pinout.jpg)](images/ESP32-WROOM_CP2102_Pinout.jpg)

  **Highly recommended:** Use a paint pen (or silver sharpie) to color-code the ESP32 pins you use. This will reduce chance of plugging in to the wrong location and shorting things out and make connecting things easier every time.

### 3. Voltage-Divider Wiring
  - The ESP32 needs to read the solar panel / Drok input voltage.
  - ESP32 GPIO-32 to solar +ve/-ve using voltage divider as follows:
  - Use a 3.3kΩ and 100kΩ resistor to make a [voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) to drop the input voltage down to within 3.3 for the ESP. Check your wiring with a volt meter before connecting it to your ESP.

  | ![voltage divider wiring](images/layed_out.jpg) |
  | --- |
  | an older example of a Drok and voltage divider wired up to XT60 connectors |


### 4. Cooling
  - The DROK's fan only starts at either 3 or **5A**... and it'll overheat and die after a short time with far less current.
  - You'll use the LM2596 (or LM2596-HV) regulator to power the included fan instead (or add in your own larger/quieter fan instead).
  - Wire the Drok's output screw-terminals to both your battery _and_ your LM2596's input. Don't connect the output yet.
  - Wire a jumper between the Drok's hidden output-enabled pin and the LM2596 hidden *ENABLE* pin.
    - This means your fan will only come on when the Drok output is enabled. Perfect.

     [![wiring](images/psufan_enabled_thumbnail.jpg)](images/psufan_enabled.jpg)[![wiring](images/psufan_side_thumbnail.jpg)](images/psufan_side.jpg)

  - On the LM2596: Desolder the furthest-right pin while gently bending it up with a small screwdriver or knife. Solder a wire from that to:
  - The Drok's pin on the bottom right next to the 'R032' jumper. See the photo.


**PRO TIP**: _If a fan fails usually you'll just kill a MOSFET on your Drok. That's repairable. See the [parts list](Step-1-Parts-List) optional section for a replacement_ and ask Tim about it on [discord](https://discord.gg/GtR3JShfGu).

### 5. Set LM2596 output voltage _before connecting fan_
  - First power-up the LM2596 and adjust the output voltage (using a screwdriver on the blue screw-potentiometer). I find they usually need to be turned counterclockwise ~4 times.
    - Turn it down to 5V, connect your fan, then adjust to where you'd like.
  - Connect to your fan with a wire. Regular 0.1" headers plug into fan connectors fine.

### 6. Optional: 3d-print a case
  - The Drok PSU is awfully exposed... so I designed a case. Here's my [thingiverse design](https://www.thingiverse.com/thing:3778560) which prints in ~1.5h without supports.

### 7. Temperature monitoring
  - development pending - [Adjust Charging for Temperature Changes](https://github.com/opensolarproject/OSPController/issues/20)
  - pin 13(GPIO12) / 1(3.3V) / 38(GND) to DS18B20 module.

## Fixing unstable involt measurements

  Two potential issues:

  1. The ESP32's ADC is notoriously _horifficly_ bad. Nonlinear noisy crap. See [this article](https://www.instructables.com/Do-You-Know-About-ESP32-ADC-Adjustment/). The MPPT algorithm is resilient to this, it only needs to be accurate around the battery voltage.
  2. **Use extra-thick gauge wires between the PSU and your battery**. Too thin gauge wires on the output of a switching DC supply will create transient voltage spikes in everything– definitely including your serial wires to your ESP32.

The next step is to setup the wifi and setup mqtt database. [Head there now!](Step-3-Software-Setup)
