| [Home](Home) | [1:Parts](Step-1-Parts-List) | [2:Hardware](Step-2-Hardware-Build) | [3:Software](Step-3-Software-Setup) | [4:Data](Step-4-Data-Visualization) | [5:Wiring](Step-5-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

## Charts, visualization, graphs, oh my!
Why else would you connect your stuff to the network than to have pretty data visualization??
Right now there a few main ways for visualization I really recommend:

 1. Grafana + InfluxDB servers
    - Requires a linux system to run as a server, a Raspberry Pi works great. 
    - I recommend this if you've already got one running anyway.
    - Hands-down the best charting, customizability, prettiest, most open-source, option.
    - Most difficult / involved to setup.
    - Here's the [JSON model](grafana-model.json) I created for my dashboard, feel free to start with that! Please share your results and improvements!
 
 1. [Adafruit.io](https://adafruit.io) (or perhaps thingsboard.io) Online Service
    - Free, but limited number of data-streams and limited data rate
    - Gorgeous data plotting and widgets, nice customizable dashboards
    - You can easily download historical data, use their API to access things, script IFTTT integrations, etc
 
 2. [MQTT Explorer](http://mqtt-explorer.com) App
    - Free MQTT graphical client that has great real-time charting built in
    - Great for debugging full-speed behavior with no limits
 
 3. [Home Assistant](https://www.home-assistant.io) Open Source Smart Home Server
    - Gives great little 24h data charts with very little configuration

Guides for these are forthcoming! Join the _Discord Channel_ [discord.gg/GtR3JShfGu](https://discord.gg/GtR3JShfGu) and I'll help you get set up and write the docs.

| [![dashboard charts](images/charts-grafana.png)](Step-4-Data-Visualization) |
:-------------------------:|
| A dashboard view using Grafana (for charts) and InfluxDB (for data storage) |
| ![adafruit chart](images/charts2.png) |
| Screenshot of my adafruit dashboard |
| ![MQTT Explorer App](images/charts.png) |
| Screenshot from MQTT Explorer running in real time |

