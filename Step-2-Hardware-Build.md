| [Home](Home) | [1:Parts](Step-1-Parts-List) | [2:Hardware](Step-2-Hardware-Build) | [3:Software](Step-3-Software-Setup) | [4:Data](Step-4-Data-Visualization) | [5:Wiring](Step-5-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

This project supports a few different options for DC-DC power supplies. This is the page for the DPS5005/DPS5020 supplies, the Drok is on a [separate page](Wiring-the-drok).

## Setting up the DPS5005 PSU

  | [![dps wiring](images/dps5005-wiring.jpg)](images/dps5005-wiring.jpg) | [![dps connected](images/dps5005-front.jpg)](images/dps5005-front.jpg) |
  | --- | --- |
  | Wiring of the DPS5005 | Front of the DPS connected to an ESP32 |

  - ESP32 GND to DPS's molex pin 1, ground
  - ESP32 GPIO-16(RX) to DPS pin 2
  - ESP32 GPIO-17(TX) to DPS pin 3
  - DO NOT connect _anything_ to DPS pin 4. It can only provide 5V ~50mA, it's an easy way to kill your PSU.
  - Set the DPS baud rate to 19200: hold the _up_ button while powering on the power supply to get into the configuration menu and change it from 9600. 

  That's it! Connect in your solar panel (with breaker!) to the in- & in+ screw-terminals. Connect out- out+ to your battery (with breaker!) and go to [3:Software](Step-3-Software-Setup).

## Video of the hardware build

| [![hardware build video](https://img.youtube.com/vi/8xdS9hcqlIg/maxresdefault.jpg)](https://www.youtube.com/watch?v=8xdS9hcqlIg) |
| --- |
| Hardware build youtube video ([youtu.be/8xdS9hcqlIg](https://youtu.be/8xdS9hcqlIg)) |

## Setting up the Drok

Moved to a [separate page: _Wiring the drok_](Wiring-the-drok)!
