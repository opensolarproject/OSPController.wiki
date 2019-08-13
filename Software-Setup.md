## Download, Compile, Upload
- Download (a zip of the project)[https://github.com/opensolarproject/FreeTheSun/archive/master.zip] or `git clone https://github.com/opensolarproject/FreeTheSun/`
- Open it in Arduino
  * You'll need the ESP32 core for Arduino.. see [here](https://github.com/espressif/arduino-esp32) for instructions
- Choose your ESP32 board (mine is the wemos lolin32)
- Plug in your board to USB, choose your serial port
- Upload

## Configure WiFi
- Open the Serial Port Monitor (top left button)
- You can type _help_ for a list of values, actions, and prefs
- type `wifiap mynetwork` and return, then `wifipass mypassword` (using, you know, your ap and password for your wifi)
- it should say it connected! You should now be able to `ping mppt.local` on your computer and go to http://mppt.local/ in your browser

## Configure MQTT DB (Mosquitto)
- two ways:
  * Use the serial monitor to set mqttServ, mqttUser, mqttPass, mqttFeed, then run `save` and `connect`. or:
  * `curl mppt.local --data "mqttServ=192.168.1.2&mqttUser=mpptuser&mqttPass=mypassword&mqttFeed=solar/mppt&save=on&connect=on"`

## Charts, visualization, graphs, oh my!
Why else would you connect your stuff to the network than to have pretty data visualization??
Right now there a few main ways for visualization I really recommend: Adafruit.io and MQTT Explorer.
1. [Adafruit.io](https://adafruit.io) (or perhaps thingsboard.io)
   * Free, but limited number of data-streams and limited data rate
   * Gorgeous data plotting and widgets, nice customizable dashboards
   * You can easily download historical data, use their API to access things, script IFTTT integrations, etc
2. [MQTT Explorer](http://mqtt-explorer.com)
   * Free MQTT graphical client that has great real-time charting built in
   * Great for debugging full-speed behavior with no limits
3. [Home Assistant](https://www.home-assistant.io) (if you're already running a hass server)
   * Gives great little 24h data charts with very little configuration

| [[images/charts2.png]] |
| --- |
| _here's a shot of my adafruit dashboard_ |
| [[images/charts.png]] |
| _here's a screengrab from MQTT Explorer running in real time_ |


----------
## Some MQTT DB (Mosquitto) thoughts / my setup
- Right now FreeTheSun only supports one MQTT DB (planning on changing this though).
- I personally run a mosquitto server locally then forward some variables (using a bash script) out to [adafruit.io](https://adafruit.io) for really nice charts and dashboards.
- I run Mosquitto locally unencrypted with a separate user/pass for each thing connecting-in. I then use Haproxy to forward an SSL-only port of Mosquitto out to the public internet using my already-setup let's encrypt cert. Haproxy is kinda amazeballs. (⚽️😲🏐) It'll let you forward any tcp connection of unknown protocol as now-encrypted TLS TCP. Here's what's in my haproxy.cfg:
```
#MQTT passthrough
frontend mqtt
        bind *:8883 ssl crt /etc/ssl/mysite.com/pemfile
        mode tcp
        use_backend mqttb
backend mqttb
        mode tcp
        server mqtt  127.0.0.1:1883
```
This lets you use a real, verifiable, TLS certificate with your setup. Cool.