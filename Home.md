| Home | [1:Parts](Step-1%3A-Parts-List) | [2:Hardware](Step-2%3A-Hardware-Build) | [3:Software](Step-3%3A-Software-Setup) | [4:Data](Step-4%3A-Data-Visualization) | [5:Wiring](Step-5%3A-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

<img align="left" src="https://avatars1.githubusercontent.com/u/53953954?s=200">

## Welcome to the Open Solar Project _Controller_! ☀️🕹

_DC -> DC -> DC_ Solar. With a single used solar panel, a few used batteries, and $40 in parts you can power your life, transportation and all. ESP32 Arduino + DC-DC buck-converter + Solar Panel + Battery = **internet-connected, privately hosted smart solar MPPT power system**.
<br clear="both"/>

## Join the community
Join the _Discord Channel_ [discord.gg/MRQvKR](https://discord.gg/MRQvKR) to talk shop, get ideas, get help, triage issues, and share success!

## What is this exactly?
A solar charge controller. A cheap off-the-shelf power supply + a cheap WiFi microcontroller. 

[[[images/charts2.png]]](Step-4%3A-Data-Visualization)

* Costs less than [$40 in total parts](Step-1%3A-Parts-List)
* Works with 12 - 82VDC Solar Panels, (enabling big and efficient series strings of panels!)
* Works with 3 - 60VDC batteries. Directly charge your high-voltage eBike batteries!
* Is open source, modify it as you wish!
* Connects to your MQTT smart home
* Lets you own [your own data](Step-4%3A-Data-Visualization)
* Gives you graphs and charts about your system from anywhere

It's a MPPT, [Maximum Power Point Tracking](https://en.wikipedia.org/wiki/Maximum_power_point_tracking) solar controller which means you get far more energy from your panel than if you connected it directly and full control of your charge profile– a requirement for lithium cells.

## System Block Diagram
[[images/block_diagram.png]]

## What it looks like
[[images/roof.jpeg]]
[[images/layed_out.jpeg]]

## What can you power with DC anyway?
Most things in your life run on DC, you're just wasting power converting AC->DC with a trillion little 'wall-worts'. Get a couple super-efficient DC-DC converters and power:
- Your ebike, escooter .. eunicycle? I use a cheap high-power [DC-DC boost converter](https://www.amazon.com/Numerical-Regulator-10V-120V-Converter-Adjustable/dp/B01GFVI6R6)
- Your 3D printer! They mostly all run at 24V, peak ~8A (when the bed is heating)
- Your lights– led arrays, fairy lights, recessed lighting
- Your laptop (I use this [USB-C power adapter](https://www.coolgear.com/product/usb-car-charger-board-60w-high-power-pcb) which accepts 12V up through the 28V max of my lifepo4 packs- and will output 20V/3A. My macbook is very happy)
- Your router & cable internet modem! When your power goes out your cable connection _almost never_ does too. I've provided internet to my whole building during our recent blackout. These devices usually run on 12V, those DC-DC converters cost pennies.
- A classic AC inverter to power your fridge, washer-dryer, etc.

## Go fourth, build one!
Head over to the [parts list and build steps](Step-1%3A-Parts-List) page!

## About me / this project
Here's a page on [the story](About) of this project and the reason for its being