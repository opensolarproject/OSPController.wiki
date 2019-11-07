| [Home](Home) | 1:Parts | [2:Hardware](Step-2%3A-Hardware-Build) | [3:Software](Step-3%3A-Software-Setup) | [4:Data](Step-4%3A-Data-Visualization) | [5:Wiring](Step-5%3A-Wiring-Things) | [About](About) |
| --- | --- | --- | --- | --- | --- | --- |

## MPPT Parts List
| Thing | ~Price | Links | Notes |
| --- | --- | --- | --- |
| Power Supply | $22-30 | [amazon](https://www.amazon.com/gp/product/B071LGTTRN) or [direct from drok](https://www.droking.com/power-supply-module-dc10v-75v-to-0-60v-12a-720w-buck-converter-voltage-regulator-cnc-control-module-dc-12v-24v-36v-48v-adapter) | The Drok DKP6012 |
| ESP32 | $8 | [amazon](https://www.amazon.com/gp/product/B07PP1R8YK) | (almost any esp32 will work) |
| 80mm CPU Fan | $2-$8 | [amazon example](https://www.amazon.com/gp/product/B00N1Y50QQ) | any cheap thing you've got will do, 5V/12V whatever |
| Fan regulator | $2-$8 | [amazon 5pack](https://www.amazon.com/gp/product/B07KQ6ZFXG) | the LM2596 |
| Caps & resistors | $0.02-$8 |  | _Need_ a couple of 1.0 µF (or so) Capacitors and common 1-100k resistors (depending on your input voltage). They smooth out the incoming voltage otherwise it's unmeasurable. If you don't have any get a variety pack from [amazon](https://www.amazon.com/RLECS-Electronic-Assortment-Monolithic-Capacitors/dp/B07YJPG78C) or aliexpress. |

  - _bonus pro-tip: replacement transistors work great. Just in case your fan dies and your drok fails– 99% chance it just needs a new one of these: [amazon](https://www.amazon.com/gp/product/B00CHTLAIS). Probably won't need them but just in case._

## Solar install
* _Go to the [wiring page](Step-5%3A-Wiring-Things) for more info on how I'm _not an expert_ on the outdoor part of a solar power system! These are some general things you'll need, not an exhaustive list._

| Thing | ~Price | Notes |
| --- | --- | --- |
| Solar panel(s) | $50-200 | Check your local craigslist, set up an email alert for the price range you want. Ideally you'll want to check for [hot spots](https://review.solar/solar-panel-hot-spot/) |
| Outdoor Wire | ~$30 | You need UV resistant solar cabling, look for _solar cabling_ at your favorite store. [this looks about right](https://www.amazon.com/gp/product/B01D7VBKMK). 12AWG is okay for 10A max. |
| Zip Ties | ~5 | You'll want zip ties to strain-relief everything so the connectors don't fail over time, _especially_ outdoors. |
| Connectors | $5-20 | Connecting to your panel outdoors will usually use IP67 MC4 solar connectors [like these](https://www.amazon.com/dp/B07R8BXH6B). |

## Battery install
| Thing | ~Price | Links | Notes |
| --- | --- | --- | --- |
| Batteries | depends | | You can directly charge your ebike battery.. or, like I do, charge a stationary battery during the day and then run & charge everything from that any time you'd like. Search craigslist for LiFePO4, there's often lots of used batteries if you do some research. jehugarcia [on youtube](https://www.youtube.com/user/jehugarcia) has lots of tutorials, hook-ups, and tips. |
| DC Breaker | ~$23 | [amazon example](https://www.amazon.com/Tocas-Surface-Mount-Circuit-Breakers-Waterproof/dp/B07D7T3ZR5) | Wire this between your battery and everything else. You _NEED_ fuses on your battery. My LiFePO4 batteries will put _several thousand_ amps through any short-circuit for example. Any crushed wire or inadvertent connection should set you back a $0.50 fuse– _not your life_. |
| Fuse block | $10-30 | [amazon search](https://www.amazon.com/s?k=Fuse+Block+with+fuses+6) | Fuse blocks give you per-device fusing and a nice way to distribute power without soldering some sort of wiring harness (bad idea). May want some extra fuses: [amazon search](https://www.amazon.com/s?k=automotive+fuses) (or just ask for a few at a car repair shop) |
| Indoor wiring | $10-30 | | Indoor wiring is up to you. Since you've *installed fuses/breakers* (so you won't short circuit your battery when when your cable breaks) you can use the appropriate gauge speaker wire to wire your gadgets. |
| Indoor connectors | | | For your indoor connectors use whatever you'd like. I use XT-60, there's also Anderson powerpulls, nylon marine connectors, Deans, etc. |

### Next step, [build the hardware](Step-1%3A-Parts-List)
