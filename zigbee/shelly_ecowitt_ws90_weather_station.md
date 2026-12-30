---
title: "Shelly Ecowitt WS90 Zigbee weather station"
description: "Everything about the Shelly Ecowitt WS90 weather station: the Zigbee/Bluetooth version. Use cases, power, mounting, Zigbee2MQTT, Home Assistant integration and firmware updates."
category: Zigbee
tags: [weather, temperature, Home Assistant, humidity, Zigbee, garden, waterproof, local, outdoor, plants, rain, weer, air quality]
image: /zigbee/images_weather_station/ws90_weather_station_irl.jpg
permalink: /zigbee/shelly_ecowitt_ws90_weather_station
last_modified_at: 2026-12-30
---

# Shelly WS90 Zigbee weather station
*Made by Ecowitt*

<div style="float:right; margin-left:15px; max-width:200px">
<a href="/zigbee/images_weather_station/ws90_weather_station_irl.jpg">
<img src="/zigbee/images_weather_station/ws90_weather_station_irl.jpg" width="100%" alt="Shelly Ecowitt WS90 Zigbee weather station with bird spike ring on a black pole in the garden">
</a>
<em style="display:block; text-align:center">my Shelly Ecowitt WS90 in the garden</em>
</div>

The Shelly Ecowitt WS90 Zigbee 7-in-1 weather station is a solar powered outdoor weather station which measures temperature, humidity, wind, rain, light, UV and air pressure.

This page is about the Zigbee version, made together with Shelly. You find here many practical tips to get the most out of this weather station.

There is also an original version, which uses a radio signal to an Ecowitt gateway or display.

---

## Table of Contents
<!-- TOC -->
* [Use cases](#use-cases)
  * [Automations](#automations)
  * [Notifications](#notifications)
  * [Dashboard](#dashboard)
* [Power](#power)
  * [Check if the batteries are empty](#check-if-the-batteries-are-empty)
  * [Battery shows 0%](#battery-shows-0)
  * [12&nbsp;V power supply](#12v-power-supply)
* [Mounting pole](#mounting-pole)
* [Bird spike ring](#bird-spike-ring)
* [The collaboration between Shelly and Ecowitt](#the-collaboration-between-shelly-and-ecowitt)
* [Zigbee2MQTT](#zigbee2mqtt)
  * [Pairing](#pairing)
  * [Values](#values)
  * [Known issues](#known-issues)
* [Home Assistant](#home-assistant)
* [Firmware update](#firmware-update)
  * [Update with the Shelly BLE Debug app](#update-with-the-shelly-ble-debug-app)
  * [Firmware version in Zigbee2MQTT and the BLE app](#firmware-version-in-zigbee2mqtt-and-the-ble-app)
  * [Sync the firmware version with an interview](#sync-the-firmware-version-with-an-interview)
* [Where to buy](#where-to-buy)
* [Related articles](#related-articles)
<!-- TOC -->

---
## Use cases

With your own weather station you know the exact weather at your house, instead of the values from a weather service for your region. All values are separate sensors in Home Assistant, so you can use them in automations, notifications and on a dashboard.

### Automations

* **Sunscreen and awning**: close them when there is too much wind or when it starts to rain.
* **Blinds and curtains**: close them on a hot day with a lot of sun, to keep the house cool.
* **Lights**: turn on the [lights](/buy/zigbee_lights) when it gets dark outside, based on the light sensor. This also works on dark, cloudy days.
* **Garden watering**: skip the watering when enough rain has fallen today.

### Notifications

* **Open the windows**: when it's cooler outside than inside, to cool down the house.
* **Close the windows**: when it starts to rain and a window or skylight is still open, in combination with a [contact sensor](/buy/zigbee_contact_sensor).
* **Retract the parasol**: when the wind gusts are too strong.
* **Put on sunscreen**: when the UV index is 3 or higher.
* **Nice weather to sit outside**: based on temperature, humidity, wind and UV index.
* **Cover the car or protect the plants**: when the temperature and dew point drop below zero in the evening, there is a chance of frost.

More examples are on the [home automation ideas](/ideas/home_automation_ideas#outside) page.

### Dashboard

* **Current weather**: temperature, humidity, wind speed, wind direction and UV index.
* **Rain**: the amount of rain that has fallen today.
* **Feels-like temperature**: the calculated apparent temperature, which includes the effect of wind and humidity.
* **History**: graphs of the temperature, wind gusts, rain and air pressure. Falling air pressure often means that worse weather is coming.

The station only measures the current weather. For a forecast, combine it with a weather service, see the [weather dashboard examples](/homeassistant/homeassistant_dashboard_weather). You can show it all on a [wall tablet](/homeassistant/homeassistant_dashboard_tablet_in_kiosk_mode) or a [stretch display](/projects/stretch_display).

---
## Power

<div style="float:right; margin-left:20px; max-width:180px">
<a href="/zigbee/images_weather_station/ws90_batteries.jpg">
<img src="/zigbee/images_weather_station/ws90_batteries.jpg" width="100%" alt="Two AA batteries in the battery compartment of the WS90 weather station, below the north arrow" loading="lazy">
</a>
<em style="display:block; text-align:center">the two AA batteries go in the compartment below the north arrow</em>
</div>

The WS90 doesn't need wall power. It runs on solar, with two AA batteries as backup. The station does not charge these batteries, it stores the solar energy in a built-in super capacitor, a small energy buffer that works like a fast-charging internal battery ([Ecowitt manual](https://oss.ecowitt.net/uploads/20251226/WS90%20Manual.pdf)):

* **On solar**: the solar panel is the main power source. It powers the station and charges the super capacitor. After a day with enough sun (more than 4 hours above 20,000&nbsp;lux) the capacitor voltage should peak between 3.5 and 5.5&nbsp;V. You can check this with the capacitor voltage value in Home Assistant.
* **On batteries**: when there was not enough light lately, the station uses the AA batteries until the sun is back. The batteries are also needed to start the station the first time.

Use non-rechargeable lithium batteries. Ecowitt advises against rechargeable ones (NiMH or NiCd), and alkaline batteries can leak when the heater is used.

### Check if the batteries are empty

In Zigbee2MQTT you can follow the batteries with these [values](#values):

| Value | New batteries | What to look for |
|---|---|---|
| `voltage` | about 3100&nbsp;mV | The most reliable value. It drops slowly when the batteries run out. Replace them when it keeps falling, also on sunny days |
| `battery` | 100% | Battery level calculated from the voltage. Lithium batteries keep almost the same voltage until they are nearly empty, so this value can drop late and fast |
| `capacitor_voltage` | | Shows if the solar panel delivers enough energy. When it stays low for days, the station runs on its batteries |
| `last_seen` | a few minutes ago | When this time is old, the station stopped sending. Then both the capacitor and the batteries are empty, or the Zigbee connection is lost |

### Battery shows 0%

On my station `battery` showed 0% right after the firmware update to 1.1.6, while the batteries were new. Later it showed 100%. I found no reports of this as a known issue, so I can't say for sure if the firmware update fixed it or if the station just hadn't sent a battery report yet. Zigbee2MQTT only knows the battery level after the station has sent it, until then the value can be 0 or outdated.

To get an accurate value:

1. Update the station to the latest [firmware](#firmware-update).
2. Wake the station by pressing the CAL button three times.
3. Read the value right away: in the Zigbee2MQTT frontend, press the refresh button next to `battery` on the `Exposes` tab. Or via MQTT, where `ws90` is the name of your device:

```
topic: zigbee2mqtt/ws90/get
payload: {"battery": ""}
```

Check `voltage` too. When it's about 3100&nbsp;mV, the batteries are fine, whatever `battery` says.

A related, known issue: with a weak Zigbee connection the station could send all values as 0 at once ([issue](https://github.com/Koenkk/zigbee2mqtt/issues/31048)). Newer versions of Zigbee2MQTT ignore these zero messages, so keep Zigbee2MQTT up to date.

Use `last_seen` in Home Assistant for a notification when the station has been silent for more than an hour. In Zigbee2MQTT, turn on the `last_seen` setting first, under Settings > Advanced.

### 12&nbsp;V power supply

A 12&nbsp;V power supply is optional, but it is useful when you live in a region with:

* **Frost and snow**: it powers the built-in heater, which melts snow and ice. Ecowitt recommends this, because snow affects the wind measurement.
* **Long dark winter days**: the solar panel then gets too little light and the station runs mainly on its batteries. Without any sunlight, Ecowitt estimates that they last 3 to 4 months in dry weather and 1 to 2 months with continuous rain.

<div style="float:right; margin-left:20px; max-width:180px">
<a href="/zigbee/images_weather_station/shelly_ecowitt_ws90_power_cable_connector.jpg">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_power_cable_connector.jpg" width="100%" alt="Power cable connector of the Shelly Ecowitt WS90 weather station">
</a>
<em style="display:block; text-align:center">the power cable connector on the WS90</em>
</div>

The part that looks like an antenna at the bottom of the station is not an antenna. It is a short cable with a waterproof connector, to optionally hardwire the station to the 12&nbsp;V power supply. The power supply and the extension cable are sold separately. If you run the station on solar and batteries, you don't need this connector.

This set with a 10&nbsp;m extension cable keeps the station powered during long dark days and melts snow and ice around the wind sensor, so you get more accurate wind data in winter. The heater turns on below 0&nbsp;°C. It only heats the wind sensor, not the rain sensor on top.

<div class="hp-tiles hp-options hp-full hp-img-narrow">
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://link.amazon/B06ET1pmt" target="_blank"><img src="/zigbee/images_weather_station/ws90_12v_power_supply_extension_cable.jpg" alt="Ecowitt 12 V power supply with 10 m extension cable for the WS90 weather station" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Accessory</span><strong>Ecowitt 12&nbsp;V power supply with 10&nbsp;m extension cable</strong>
<p>12&nbsp;V/1&nbsp;A power supply and extension cable, also suitable for the Shelly version of the WS90.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a class="hp-stretch-link" href="https://link.amazon/B06ET1pmt" target="_blank">Amazon</a>
</p>
</div>
</div>
</div>

---
## Mounting pole

Use a pole with an outer diameter of 25&nbsp;mm (1 inch). The pole slides into the hole at the bottom of the WS90 and is fixed with a bolt.

The closest product I could find to mount it was a black curtain rod as the pole, with a matching curtain rod bracket as the mount:

<div style="display:flex; justify-content:center;">
<div>
<a href="/zigbee/images_weather_station/ws90_with_holder.jpg">
<img src="/zigbee/images_weather_station/ws90_with_holder.jpg" alt="WS90 weather station on a black curtain rod, held by a curtain rod bracket on a wooden post" style="max-height:350px; width:auto;" loading="lazy">
</a>
<em style="display:block; text-align:center">my WS90 on a curtain rod, held by a curtain rod bracket</em>
</div>
</div>

<div class="hp-tiles hp-options hp-full hp-img-narrow">
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://www.gamma.nl/assortiment/intensions-classic-roede-28-mm-zwart-120-cm/p/B226397" target="_blank"><img src="/zigbee/images_weather_station/curtain_rod_black_28mm.jpg" alt="Black 28 mm curtain rod used as weather station pole" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Mounting</span><strong>Intensions Classic curtain rod, black</strong>
<p>Curtain rod of 120&nbsp;cm, sold as 28&nbsp;mm, used as the pole.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a class="hp-stretch-link" href="https://www.gamma.nl/assortiment/intensions-classic-roede-28-mm-zwart-120-cm/p/B226397" target="_blank">Gamma</a>
</p>
</div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://www.gamma.nl/assortiment/wand-plafondsteun-gordijnroede-industrieel-mat-zwart/p/B137015" target="_blank"><img src="/zigbee/images_weather_station/rod_holder.jpeg" alt="Matte black curtain rod bracket used as pole mount" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Mounting</span><strong>Industrial curtain rod bracket, matte black</strong>
<p>Wall and ceiling bracket, used as the mount. Not made for outdoor use. I'm going to buy a new one and spray it with transparent lacquer, to test if that protects it against the weather or if I need an outdoor-proof alternative, like the RVSLand one.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a class="hp-stretch-link" href="https://www.gamma.nl/assortiment/wand-plafondsteun-gordijnroede-industrieel-mat-zwart/p/B137015" target="_blank">Gamma</a>
</p>
</div>
</div>
</div>

An outdoor-proof alternative is this tube holder of 316 stainless steel. I haven't tested it myself. The ring is made for a tube of exactly 28&nbsp;mm, so measure your pole first. Use two holders, spaced well apart, to keep the pole steady in the wind.

<div class="hp-tiles hp-options hp-full hp-img-narrow">
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://rvsland.nl/buishouder-buiskoppeling-28mm-rvs316" target="_blank"><img src="/zigbee/images_weather_station/stainless_steel_tube_holder_28mm.jpg" alt="Stainless steel wall mounted tube holder for a 28 mm tube" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Mounting</span><strong>Stainless steel tube holder, 28&nbsp;mm</strong>
<p>316 stainless steel holder with a wall distance of 51&nbsp;mm. A hex screw locks the tube. Screws for the wall are not included.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a class="hp-stretch-link" href="https://rvsland.nl/buishouder-buiskoppeling-28mm-rvs316" target="_blank">RVSLand</a>
</p>
</div>
</div>
</div>

---
## Bird spike ring

The flat top of the station is an attractive spot for birds. The rain, light and UV sensors and the solar panel are all on that top, so a sitting bird or its droppings can affect the measurements and the charging. A ring with metal spikes around the top keeps birds away.

<div style="display:flex; justify-content:center;">
<div>
<a href="/zigbee/images_weather_station/ws90_bird_spike_irl.jpg">
<img src="/zigbee/images_weather_station/ws90_bird_spike_irl.jpg" alt="Shelly Ecowitt WS90 weather station with a metal bird spike ring around the top" style="max-height:350px; width:auto;" loading="lazy">
</a>
<em style="display:block; text-align:center">the bird spike ring on my WS90</em>
</div>
</div>

<div class="hp-tiles hp-options hp-full hp-img-narrow">
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://link.amazon/B052QzGOy" target="_blank"><img src="/zigbee/images_weather_station/ws90_bird_spike_ring.jpg" alt="Anti bird spike ring mounted on a WS90 weather station" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Accessory</span><strong>Anti bird spike ring</strong>
<p>Ring with metal spikes that clamps around the top of the weather station.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a class="hp-stretch-link" href="https://link.amazon/B052QzGOy" target="_blank">Amazon</a>
</p>
</div>
</div>
</div>

---
## The collaboration between Shelly and Ecowitt

Shelly and Ecowitt are two different companies that work together on the "WS90 Powered by Shelly". Ecowitt, from China, makes weather stations and builds the WS90. Shelly, from Bulgaria, makes smart home devices and provides the connectivity: a ShellyX chip with Zigbee and Bluetooth at the same time.

So it is not a Shelly-designed station with an Ecowitt name on it: the manufacturer is Shenzhen Fine Offset Electronics (Ecowitt), and Shelly Europe is the importer. Both products are listed on the [Ecowitt](https://www.ecowitt.com/shop/goodsDetail/372) and [Shelly](https://www.shelly.com/products/ecowitt-ws90-7-in-1-weather-station) sites.

The Shelly version broadcasts its measurements [every 8.8 seconds over Bluetooth](https://shelly-api-docs.shelly.cloud/docs-ble/Devices/BLU_ZB/wstation) (BTHome format) and reports over Zigbee at the same time. Shelly does not document an interval for Zigbee. It measures practically the same as the original, see the [comparison of the measurements](/buy/zigbee_weather_station#measurements-compared).

---
## Zigbee2MQTT

The Shelly version is supported by Zigbee2MQTT as [WS90](https://www.zigbee2mqtt.io/devices/WS90.html). 

### Pairing

Press the calibration (CAL) button twice, pairing mode is then active for 3 minutes.

The device sleeps by default, so wake it before sending commands.

### Values

Zigbee2MQTT shows these values. The example values come from my own station on a cloudy, rainy December morning. Values marked *calculated* are not measured by the station, Zigbee2MQTT calculates them from the other values.

| Value | Example | Unit | Description |
|---|---|---|---|
| `temperature` | 7.6 | °C | Outside temperature |
| `humidity` | 98 | % | Relative humidity of the air |
| `pressure` | 1006 | hPa | Air pressure, measured in the station itself |
| `pressure_trend` | 0 | hPa/h | *Calculated*. Change of the air pressure per hour. A negative value means the pressure is falling, which often means worse weather is coming |
| `dew_point` | 7.3 | °C | *Calculated*. Temperature at which water vapour turns into dew or fog. Close to the temperature means a high chance of fog or dew |
| `apparent_temperature` | 7.7 | °C | *Calculated*. Feels-like temperature, which includes the effect of wind and humidity |
| `wind_chill` | 7.6 | °C | *Calculated*. Feels-like temperature in cold and windy weather |
| `humidex` | 7.7 | °C | *Calculated*. Feels-like temperature in warm and humid weather |
| `heat_stress` | 8 | % | *Calculated*. Heat stress from 0 to 100%, how heavy the heat is for the body |
| `wind_speed` | 0 | m/s | Current wind speed |
| `gust_speed` | 0.7 | m/s | Speed of the strongest wind gust |
| `wind_direction` | 279 | ° | Direction the wind comes from: 0 is north, 90 east, 180 south and 270 west |
| `rain_status` | true | | `true` when it's raining at this moment |
| `precipitation` | 0.8 | mm | Amount of rain counted by the station |
| `rain_rate` | 0 | mm/h | *Calculated*. Amount of rain per hour |
| `illuminance` | 11316 | lx | Light intensity. Direct sunlight gives up to 100,000&nbsp;lx and more |
| `uv_index` | 0 | | UV index, from 0 to 15. From 3 you need sunscreen |
| `weather_condition` | partlycloudy | | *Calculated*. Weather type, such as sunny, cloudy, rainy or snowy |
| `battery` | 100 | % | Battery level of the AA batteries |
| `voltage` | 3100 | mV | Voltage of the AA batteries, 3100&nbsp;mV is about 1.55&nbsp;V per battery |
| `capacitor_voltage` | 1.8 | V | Voltage of the super capacitor that stores the solar energy, see [Power](#power) |
| `linkquality` | 58 | | Zigbee signal strength, from 0 to 255. Higher is better |
| `last_seen` | 2026-12-21T10:33:32Z | | Time of the last message from the station |

Source of the descriptions and units: [Zigbee2MQTT WS90 page](https://www.zigbee2mqtt.io/devices/WS90.html).

### Known issues

- Zigbee OTA updates are not supported yet, see [Firmware update](#firmware-update) for how to update over Bluetooth.
- Known problems and their fixes or workarounds: see the [Zigbee2MQTT issues for the WS90](https://github.com/Koenkk/zigbee2mqtt/issues?q=is%3Aissue%20WS90) on GitHub, both open and closed.

---
## Home Assistant

The station shows up in Home Assistant like any other Zigbee device, no extra integration or Ecowitt cloud account is needed.

It is not compatible with Ecowitt gateways or displays, and you cannot connect [other Ecowitt sensors](/buy/zigbee_weather_station#adding-other-ecowitt-sensors-wh51-soil-moisture-and-more) to it, such as the WH51 soil moisture sensor. Use a [Zigbee soil sensor](/buy/zigbee_outdoor_soil_sensor) instead.

---
## Firmware update

The firmware of the Shelly version is updated over Bluetooth. There are two ways:

* **Shelly BLE Debug app**: connects your phone directly to the WS90, no gateway needed. Available for [Android](https://play.google.com/store/apps/details?id=cloud.shelly.bledebug) and [iPhone](https://apps.apple.com/us/app/id6449539118). Stay close to the station during the update. Shelly recommends the slow OTA option on Android, because it is more reliable.
* **Shelly Smart Control app**: the normal Shelly app. This one also needs a Bluetooth gateway to connect to the WS90, such as the Shelly BLU Gateway or a Shelly Plus, Pro, Gen3 or Gen4 device.

Don't interrupt the update. If it fails, the station [stays in bootloader mode](https://shelly-api-docs.shelly.cloud/docs-ble/common) and you have to run the update again.

### Update with the Shelly BLE Debug app

1. Open the app close to the station and select `ShellyWeatherStation-...` in the list.
2. Press `OTA`. On Android, turn on `Slow OTA` first.
3. If the app asks you to press a button, press the CAL button on the station once.
4. Choose `Stock` to install the latest official firmware. `Custom...` is for your own firmware file and voids the warranty.
5. Wait for the message `Update complete`.

During the update the station can appear twice in the list, the second one in red. That is the station in bootloader (update) mode.

### Firmware version in Zigbee2MQTT and the BLE app

Both show the firmware of the same station, but they get it in a different way:

| | Shelly BLE Debug app | Zigbee2MQTT |
|---|---|---|
| Connection | Bluetooth, directly to the station | Zigbee, via your coordinator |
| Where | Connect to the station and press `Read` | `Firmware ID` on the `About` tab of the device |
| Version shown | The firmware that is on the station now | The version stored at the last interview |
| Can update the firmware | Yes | No |

The `Firmware ID` looks like `250829/v1.1.4@92` or `251015/v1.1.6@62`. The part after the `v` is the version number, the first part looks like the build date (year, month, day).

After an update over Bluetooth, Zigbee2MQTT can still show the old version. That doesn't mean the update failed, Zigbee2MQTT just hasn't read the new version yet. This also happened with my station: after a successful update the `Firmware ID` was still `250829/v1.1.4@92`. After an [interview](#sync-the-firmware-version-with-an-interview) it changed to `251015/v1.1.6@62`.

The original Ecowitt WS90 has its own firmware with other version numbers, such as V1.6.3 in the [Ecowitt release notes](https://oss.ecowitt.net/uploads/20261113/WS90%20Firmware%20Release%20Notes.pdf). Don't compare these with the Shelly version numbers and don't use those files for the Shelly version.

### Sync the firmware version with an interview

With an interview, Zigbee2MQTT asks the station again for its basic information, including the firmware version. Zigbee2MQTT does this by itself when you pair a device. After a firmware update you can [start it manually](https://www.zigbee2mqtt.io/guide/usage/mqtt_topics_and_messages.html):

1. Open the station in the Zigbee2MQTT frontend and go to the `About` tab.
2. Press the blue `i` button (Interview) at the bottom, the third one. The orange button next to it is Reconfigure, you don't need that one.
3. Wait until the `Interview state` has a green check mark and check the `Firmware ID`.

You can also start the interview via MQTT, where `ws90` is the name of your device:

```
topic: zigbee2mqtt/bridge/request/device/interview
payload: {"id": "ws90"}
```

If the interview fails, the station was probably asleep. Press the CAL button on the station three times and try again. If it keeps failing, pair the station again.

---
## Where to buy

Interested in buying one yourself?

<div class="hp-tiles hp-options hp-full hp-img-narrow">
<div class="hp-card hp-tile hp-tile-stretch">
<span class="hp-pick" tabindex="0" role="img" aria-label="I use this myself." data-tip="I use this myself.">&#10003;</span>
<a href="https://link.amazon/B09utNgSY" target="_blank"><img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.avif" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90</strong>
<p>Shelly Ecowitt WS90 7-in-1 wireless outdoor weather station.<br>
Solar powered, Zigbee/Bluetooth version compatible with Shelly gateway and Zigbee2MQTT.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a class="hp-stretch-link" href="https://link.amazon/B09utNgSY" target="_blank">Amazon</a>
</p>
</div>
</div>
</div>

---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_faq">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg" alt="Shelly Ecowitt WS90 weather station FAQ" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">FAQ</span><strong>Shelly Ecowitt WS90 FAQ</strong><p>Short answers about Home Assistant, pairing, batteries, winter use, mounting and firmware.</p></div>
</a>
<a class="hp-card hp-tile" href="/buy/zigbee_weather_station">
<img src="/buy/images_weather/ecowitt_display.avif" alt="Ecowitt weather station with display" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Best buy tips</span><strong>Weather stations - Best Buy Tips</strong><p>Comparison of all WS90 models, with Zigbee or with an Ecowitt gateway or display, and where to buy them.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_tablet_in_kiosk_mode">
<img src="/homeassistant/images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png" alt="Home Assistant dashboard: on a tablet in Kiosk mode" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard: on a tablet in Kiosk mode</strong><p>Guide on how to show your Home Assistant dashboard on a tablet in kiosk mode with Fully Kiosk Browser</p></div>
</a>
</div>
