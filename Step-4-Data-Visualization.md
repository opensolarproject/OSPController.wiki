| [Home](Home) | [1:Parts](Step-1-Parts-List) | [2:Hardware](Step-2-Hardware-Build) | [3:Software](Step-3-Software-Setup) | [4:Data](Step-4-Data-Visualization) | [5:Wiring](Step-5-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

## Charts, visualization, graphs, oh my!
Why else would you connect your stuff to the network than to have pretty data visualization??
Right now there a few main ways for visualization I really recommend: Adafruit.io and MQTT Explorer.

 1. [Adafruit.io](https://adafruit.io) (or perhaps thingsboard.io)
    - Free, but limited number of data-streams and limited data rate
    - Gorgeous data plotting and widgets, nice customizable dashboards
    - You can easily download historical data, use their API to access things, script IFTTT integrations, etc
 
 2. [MQTT Explorer](http://mqtt-explorer.com)
    - Free MQTT graphical client that has great real-time charting built in
    - Great for debugging full-speed behavior with no limits
 
 3. [Home Assistant](https://www.home-assistant.io) (if you're already running a hass server)
    - Gives great little 24h data charts with very little configuration

![](images/charts2.png)
Screenshot of my adafruit dashboard

![](images/charts.png)
Screenshot from MQTT Explorer running in real time
