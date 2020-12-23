| [Home](Home) | [1:Parts](Step-1-Parts-List) | [2:Hardware](Step-2-Hardware-Build) | [3:Software](Step-3-Software-Setup) | [4:Data](Step-4-Data-Visualization) | [5:Wiring](Step-5-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

# Building it

## Setting up the DROK PSU

### 1. Wire the serial port
   - Solder headers _going down_ for the Drok's UART. They're on the right of the display and labeled *T G R V*.
   - _Important: The V-pin is 5V but has very little capacity. Don't use this to power your ESP32... I destroyed a Drok and an esp32 trying that_.😖

### 2. Cooling
   - The DROK's fan only starts at either 3 or **5A**... and it'll overheat and die after a couple hours at far less.
   - You'll use the LM2596 (or LM2596-HV) regulator to power the included fan instead (or add in your own larger/quieter fan instead).
   - Wire the Drok's output screw-terminals to both your battery _and_ your LM2596's input. Don't connect the output yet.
   - Wire a jumper between the Drok's hidden output-enabled pin and the LM2596 hidden *ENABLE* pin.
     - This means your fan will only come on when the Drok output is enabled. Perfect.

     [![wiring](images/psufan_enabled_thumbnail.jpg)](images/psufan_enabled.jpg)[![wiring](images/psufan_side_thumbnail.jpg)](images/psufan_side.jpg)

     - On the LM2596: Desolder the furthest-right pin while gently bending it up with a small screwdriver or knife. Solder a wire from that to:
     - The Drok's pin on the bottom right next to the 'R032' jumper. See the photo.

   - _If a fan fails usually you'll just kill a MOSFET. See the [parts list](Step-1-Parts-List) optional section for a replacement._

### 3. Set LM2596 output voltage _before connecting fan_
   - First power-up the LM2596 and adjust the output voltage (using a screwdriver on the blue screw-potentiometer). I find they usually need to be turned counterclockwise ~4 times.
     - Turn it down to 5V, connect your fan, then adjust to where you'd like.
   - Connect to your fan with a wire. Regular 0.1" headers plug into fan connectors fine.

### 4. Optional: 3d-print a case
   - The Drok PSU is awfully exposed... so I designed a case. Here's my [thingiverse design](https://www.thingiverse.com/thing:3778560) which prints in ~1.5h without supports.

## Setting up the ESP32

### 5. ESP32 to Power Supply
   - pin 16(RX) / 17(TX) / 14(GND) to R/T/G

     (_Note:_ RX to R and TX to T with Drok)

     [![wiring](images/ESP32-WROOM_CP2102_Pinout_thumbnail.jpg)](images/ESP32-WROOM_CP2102_Pinout_painted.jpg)

     I always paint a dot to align wires and pins to reduce chance of shorting out modules.

### 6. ESP32 to Solar Panel
   - pin 7(GPIO32) / 32(GND) to solar +ve/-ve using voltage divider as follows:
   - Use a 3.3kΩ and 100kΩ resistor to make a [voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) to drop the input voltage down to within 3.3 for the ESP. Check your wiring with a volt meter before connecting it to your ESP.

   ![](images/layed_out.jpg)

### 7. Temperature monitoring
   - development pending - [Adjust Charging for Temperature Changes](https://github.com/opensolarproject/OSPController/issues/20)
   - pin 13(GPIO12) / 1(3.3V) / 38(GND) to DS18B20 module.   

## Fixing unstable involt measurements

> If the input voltage is unstable you may want capacitors on the involt pin. I had to do this on an old build, shown here, but on the nodemcu boards it's not been needed.
> 
> [![wiring](images/esp-caps_thumbnail.jpg)](images/esp-caps.jpg)

The next step is to setup the wifi and setup mqtt database. [Head there now!](Step-3-Software-Setup)
