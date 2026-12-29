---
title: "Ecowitt WS90 weather station with Home Assistant"
description: "Everything about the Ecowitt WS90 weather station: the Zigbee version made with Shelly. Use cases, power, mounting, Zigbee2MQTT and firmware updates."
category: Zigbee
tags: [weather, temperature, Home Assistant, humidity, Zigbee, garden, waterproof, local]
image: /zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg
permalink: /zigbee/shelly_ecowitt_ws90_weather_station
last_modified_at: 2026-12-29
---

# Shelly WS90 weather station
*Over Zigbee*

<div style="float:right; margin-left:20px; max-width:220px">
<a href="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.avif">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.avif" width="100%" alt="Shelly Ecowitt WS90 Zigbee weather station">
</a>
</div>

The Shelly Ecowitt WS90 is a solar powered outdoor weather station for temperature, humidity, wind, rain, light and UV.

This page is about the Zigbee version, made together with Shelly, with many practical tips to get the most out of this weather station.

There is also an original version, which uses a radio signal to an Ecowitt gateway or display. See the [comparison of all WS90 models](/buy/zigbee_weather_station#differences-between-the-models) to choose the right one.

---

## Table of Contents
<!-- TOC -->
* [Use cases](#use-cases)
  * [Automations](#automations)
  * [Notifications](#notifications)
  * [Dashboard](#dashboard)
* [Power and mounting](#power-and-mounting)
  * [Power](#power)
  * [Mounting pole](#mounting-pole)
* [The collaboration between Shelly and Ecowitt](#the-collaboration-between-shelly-and-ecowitt)
* [Zigbee2MQTT and Home Assistant](#zigbee2mqtt-and-home-assistant)
* [Firmware update](#firmware-update)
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
## Power and mounting

### Power

The WS90 doesn't need wall power. It runs on solar, with two AA batteries as backup. The station does not charge these batteries, it stores the solar energy in a built-in super capacitor, a small energy buffer that works like a fast-charging internal battery ([Ecowitt manual](https://oss.ecowitt.net/uploads/20251226/WS90%20Manual.pdf)):

* **On solar**: the solar panel is the main power source. It powers the station and charges the super capacitor. After a day with enough sun (more than 4 hours above 20,000&nbsp;lux) the capacitor voltage should peak between 3.5 and 5.5&nbsp;V. You can check this with the capacitor voltage value in Home Assistant.
* **On batteries**: when there was not enough light lately, the station uses the AA batteries until the sun is back. The batteries are also needed to start the station the first time.

Use non-rechargeable lithium batteries. Ecowitt advises against rechargeable ones (NiMH or NiCd), and alkaline batteries can leak when the heater is used.

A 12&nbsp;V power supply is optional, but it is useful when you live in a region with:

* **Frost and snow**: it powers the built-in heater, which melts snow and ice. Ecowitt recommends this, because snow affects the wind measurement.
* **Long dark winter days**: the solar panel then gets too little light and the station runs mainly on its batteries. Without any sunlight, Ecowitt estimates that they last 3 to 4 months in dry weather and 1 to 2 months with continuous rain.

<div style="float:right; margin-left:20px; max-width:180px">
<a href="/zigbee/images_weather_station/shelly_ecowitt_ws90_power_cable_connector.jpg">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_power_cable_connector.jpg" width="100%" alt="Power cable connector of the Shelly Ecowitt WS90 weather station">
</a>
<em style="display:block; text-align:center">the power cable connector</em>
</div>

The part that looks like an antenna at the bottom of the station is not an antenna. It is a short cable with a waterproof connector, to optionally hardwire the station to the 12&nbsp;V power supply. The power supply and the extension cable are sold separately. If you run the station on solar and batteries, you don't need this connector.

<div style="clear:both"></div>

### Mounting pole

Use a pole with an outer diameter of 25&nbsp;mm (1 inch). The pole slides into the hole at the bottom of the WS90 and is fixed with a bolt.

## The collaboration between Shelly and Ecowitt

Shelly and Ecowitt are two different companies that work together on the "WS90 Powered by Shelly". Ecowitt, from China, makes weather stations and builds the WS90. Shelly, from Bulgaria, makes smart home devices and provides the connectivity: a ShellyX chip with Zigbee and Bluetooth at the same time.

So it is not a Shelly-designed station with an Ecowitt name on it: the manufacturer is Shenzhen Fine Offset Electronics (Ecowitt), and Shelly Europe is the importer. Both products are listed on the [Ecowitt](https://www.ecowitt.com/shop/goodsDetail/372) and [Shelly](https://www.shelly.com/products/ecowitt-ws90-7-in-1-weather-station) sites.

The Shelly version broadcasts its measurements [every 8.8 seconds over Bluetooth](https://shelly-api-docs.shelly.cloud/docs-ble/Devices/BLU_ZB/wstation) (BTHome format) and reports over Zigbee at the same time. Shelly does not document an interval for Zigbee. It measures practically the same as the original, see the [comparison of the measurements](/buy/zigbee_weather_station#measurements-compared).

## Zigbee2MQTT and Home Assistant

The Shelly version is supported by Zigbee2MQTT as [WS90](https://www.zigbee2mqtt.io/devices/WS90.html). It exposes temperature, humidity, pressure, illuminance, UV index, wind speed, wind direction, gust speed, precipitation, rain rate and battery, plus calculated values such as dew point, wind chill, humidex and apparent temperature.

- Pairing: press the calibration button twice, pairing mode is active for 3 minutes.
- Zigbee OTA updates are not supported yet, see [Firmware update](#firmware-update) for how to update over Bluetooth.
- The device sleeps by default, so wake it before sending commands.

The station shows up in Home Assistant like any other Zigbee device, no extra integration or Ecowitt cloud account is needed.

It is not compatible with Ecowitt gateways or displays, and you cannot connect [other Ecowitt sensors](/buy/zigbee_weather_station#adding-other-ecowitt-sensors-wh51-soil-moisture-and-more) to it, such as the WH51 soil moisture sensor. Use a [Zigbee soil sensor](/buy/zigbee_outdoor_soil_sensor) instead.

## Firmware update

The firmware of the Shelly version is updated over Bluetooth. There are two ways:

* **Shelly BLE Debug app**: connects your phone directly to the WS90, no gateway needed. Available for [Android](https://play.google.com/store/apps/details?id=cloud.shelly.bledebug) and [iPhone](https://apps.apple.com/us/app/id6449539118). Stay close to the station during the update. Shelly recommends the slow OTA option on Android, because it is more reliable.
* **Shelly Smart Control app**: the normal Shelly app. This one also needs a Bluetooth gateway to connect to the WS90, such as the Shelly BLU Gateway or a Shelly Plus, Pro, Gen3 or Gen4 device.

Don't interrupt the update. If it fails, the station [stays in bootloader mode](https://shelly-api-docs.shelly.cloud/docs-ble/common) and you have to run the update again.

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
