| [Home](Home) | [1:Parts](Step-1-Parts-List) | [2:Hardware](Step-2-Hardware-Build) | [3:Software](Step-3-Software-Setup) | [4:Data](Step-4-Data-Visualization) | [5:Wiring](Step-5-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

<img align="left" src="https://avatars1.githubusercontent.com/u/53953954?s=200">

## Welcome to the Open Solar Project _Controller_! ☀️🕹

_DC -> DC -> DC_ Solar. With a single used solar panel, a few used batteries, and $40 in parts you can power your life, transportation and all. ESP32 Arduino + DC-DC buck-converter + Solar Panel + Battery = **internet-connected, privately hosted smart solar MPPT power system**.
<br clear="both"/>

## Join the community
Join the _Discord Channel_ [discord.gg/GtR3JShfGu](https://discord.gg/GtR3JShfGu) to talk shop, get ideas, get help, triage issues, and share success!

## Who is this for?
This is an _enthusiasts project_ at this point. If you'd like a plug-and-play system then MPPTs are a very cheap commodity device at this point. 

This is for: ☀️ someone that's a battery-geek and wants to be able to charge any battery to any voltage (under your solar panel's mppt voltage), ☀️ someone that really wants to get an idea for how solar works, ☀️ someone who wants to do data science on their solar powered life, ☀️ someone who likes ESP32s as much as I do, and/or ☀️ you have a higher voltage solar panel / array (up to ~82V) and can't use anything else. Tell us about your setup/ideas [in the _Discord Channel_ discord.gg/GtR3JShfGu](https://discord.gg/GtR3JShfGu) and we'll help!

## What is this exactly?
A solar charge controller. A cheap off-the-shelf power supply + a cheap WiFi microcontroller. 

| [![dashboard charts](images/charts-grafana.png)](Step-4-Data-Visualization) |
:-------------------------:|
| A dashboard view using Grafana (for charts) and InfluxDB (for data storage) |


* Costs less than [$40 in total parts](Step-1-Parts-List)
* Works with 12 - 82VDC Solar Panels, (enabling big and efficient series strings of panels!)
* Works with 3 - 60VDC batteries. Directly charge your high-voltage eBike batteries!
* Now runs with different power supply options for extra flexibility
* Is open source, modify it as you wish!
* Connects with open source MQTT protocol. Add to your smart home or chart data with [beautufil graphs](Step-4-Data-Visualization).
* Lets you own [your own data](Step-4-Data-Visualization)
* Gives you graphs and charts about your system from anywhere

It's a MPPT, [Maximum Power Point Tracking](https://en.wikipedia.org/wiki/Maximum_power_point_tracking) solar controller which means you get far more energy from your panel than if you connected it directly and full control of your charge profile– a requirement for lithium cells.

## System Block Diagram
![](images/block_diagram.png)

## What it looks like
![panel on my roof](images/roof.jpg)
![DPS power supply](images/dps5005-front.jpg)
![DROK power supply](images/layed_out.jpg)

## What can you power with DC anyway?
Most things in your life run on DC, you're just wasting power converting AC->DC with a trillion little 'wall-worts'. Get a couple super-efficient DC-DC converters and power:

* Your ebike, escooter... eunicycle? I use a cheap high-power [DC-DC boost converter](https://www.amazon.com/Numerical-Regulator-10V-120V-Converter-Adjustable/dp/B01GFVI6R6)
* Your 3D printer! They mostly all run at 24V, peak ~8A (when the bed is heating)
* Your lights– led arrays, fairy lights, recessed lighting
* Your laptop (I use this [USB-C power adapter](https://www.coolgear.com/product/usb-car-charger-board-60w-high-power-pcb) which accepts 12V up through the 28V max of my lifepo4 packs- and will output 20V/3A. My macbook is very happy)
* Your router & cable internet modem! When your power goes out your cable connection _almost never_ does too. I've provided internet to my whole building during our recent blackout. These devices usually run on 12V, those DC-DC converters cost pennies.
* A classic AC inverter to power your fridge, washer-dryer, etc.

## Go fourth, build one!
Head over to the [parts list and build steps](Step-1-Parts-List) page!
Seriously, [ping the _Discord Channel_ discord.gg/GtR3JShfGu](https://discord.gg/GtR3JShfGu) with your setup/plans first. I want to get you on the right track.

## About me / this project
Here's a page on [the story](About) of this project and the reason for its being