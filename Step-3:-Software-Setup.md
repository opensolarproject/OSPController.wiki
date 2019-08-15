| [Home](Home) | [1:Parts](Step-1%3A-Parts-List) | [2:Hardware](Step-2%3A-Hardware-Build) | 3:Software | [4:Data](Step-4%3A-Data-Visualization) | [5:Wiring](Step-5%3A-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

## Download, Compile, Upload
- Download (a zip of the project)[https://github.com/opensolarproject/OSPController/archive/master.zip] or `git clone https://github.com/opensolarproject/OSPController/`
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


### Next step, [see the data](Step-4%3A-Data-Visualization)
Interested in seeing that data? Keep going.

----------
## Some MQTT DB (Mosquitto) thoughts / my setup
- Right now OSPController only supports one MQTT DB (planning on changing this though).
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