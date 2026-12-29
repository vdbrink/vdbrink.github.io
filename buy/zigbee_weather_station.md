---
title: "Weather stations - Best Buy Tips"
description: "Full-blown weather stations with Home Assistant integration that measure temperature, humidity, rain and wind. Best buy tips, including the Ecowitt Wittboy and the Shelly Zigbee WS90."
category: Buy tips
tags: [best buy tips, weather, temperature, Home Assistant, humidity, Zigbee, garden, waterproof, local]
image: /zigbee/images_weather_station/ecowitt_ws90_weather_station.jpg
permalink: /buy/zigbee_weather_station
last_modified_at: 2026-12-29
---
{% capture imgBasket %}<img src="/buy/images/basket.png" alt="" style="margin-right:5px;margin-top:4px;padding-right:2px;float:left"/>{% endcapture %}

{% capture imgZ2M %} | <img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT" style="margin-right:5px;margin-top:4px;padding-right:2px;height:15px"/>{% endcapture %}

# Weather stations

[<< Best Buy Tips overview](smart_home_best_buy_tips#outdoor-sensors)

Full-blown weather stations to detect outside temperature, humidity, rain, wind direction/speed and much more.

## Ecowitt WS90

The most popular weather station is the Ecowitt WS90.\
It measures temperature, humidity, wind speed and direction, light, UV levels and rain (a 7-in-1 solar powered station).

There are two types, which differ in how the data reaches Home Assistant:
* **Zigbee**: the version made together with Shelly. It has a Zigbee/Bluetooth module and connects directly to your Zigbee network, supported by Zigbee2MQTT.
* **Radio**: the original Ecowitt version. It transfer data wireless with a radio signal to an Ecowitt gateway or display, which passes the data on to Home Assistant via an integration.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile hp-tile-stretch">
<span class="hp-pick" tabindex="0" role="img" aria-label="I use this myself." data-tip="I use this myself.">&#10003;</span>
<a href="https://link.amazon/B09utNgSY" target="_blank"><img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.avif" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90</strong>
<p>Zigbee sensor only, no Ecowitt gateway needed.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a class="hp-stretch-link" href="https://link.amazon/B09utNgSY" target="_blank">Amazon</a>
</p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4osbuDp" target="_blank"><img src="/zigbee/images_weather_station/ecowitt_ws90_weather_station.jpg" alt="Ecowitt GW2001 Wittboy Weather Station" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Radio</span><strong>Ecowitt GW2001 Wittboy</strong>
<p>With GW2000 Wi-Fi gateway.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a href="https://s.click.aliexpress.com/e/_c4osbuDp" target="_blank">AliExpress</a> |
<a href="https://link.amazon/B05zFMwmo" target="_blank">Amazon</a>
</p>
</div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://s.click.aliexpress.com/e/_oBO5vtN" target="_blank"><img src="images_weather/ecowitt_display.avif" alt="Ecowitt HP2564 Wittboy Weather Station" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Radio</span><strong>Ecowitt HP2564 Wittboy</strong>
<p>With HP2560 7" display, which is also the gateway.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://s.click.aliexpress.com/e/_oBO5vtN" target="_blank">AliExpress</a></p>
</div>
</div>
</div>

<br>

Read all about the Zigbee Ecowitt Shelly WS90 on my own page: 
<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_weather_station">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.avif" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90 weather station</strong><p>This Zigbee 7-in-1 weather station is a solar powered weather station which measures temperature, humidity, wind, rain, light, UV and air pressure.</p></div>
</a>
</div>

---
## Model numbers explained

Ecowitt sells the sensor and the receiver separately and in bundles, which makes the names confusing:

- **Ecowitt WS90**: the outdoor sensor array only (temperature, humidity, wind, rain, light, UV). It cannot talk to Home Assistant on its own.
- **Shelly WS90**: the same housing and weather measurements, but with a Zigbee/Bluetooth module instead of the 868&nbsp;MHz radio. It also measures air pressure itself.
- **GW2000**: a Wi-Fi/Ethernet gateway (receiver). It collects the WS90 data over 868&nbsp;MHz (EU) and pushes it to your network. It has its own temperature, humidity and pressure sensor. The suffix letter (A, B or C) stands for the [radio frequency](#radio-frequency-per-region).
- **GW2001**: the Wittboy bundle, a GW2000 plus a WS90.
- **HP2560**: a 7" colour display console that is also a gateway, so the same job as the GW2000 plus a screen.
- **HP2564**: the Wittboy bundle with the screen, an HP2560 plus a WS90.

### Radio frequency per region

The original Ecowitt devices are sold in three radio frequencies. This page mentions 868&nbsp;MHz, the European version. Some models show the frequency as a letter in the model number, for example GW2000A:

| Letter | Frequency | Region |
|---|---|---|
| A | 868&nbsp;MHz | Europe |
| B | 915&nbsp;MHz | North America |
| C | 433&nbsp;MHz | Most other regions, such as Australia |

- The sensor and the gateway or display must use the same frequency, otherwise they cannot work together. This also applies to sensors you add later.
- Do you already own an Ecowitt device? The frequency is usually printed on the device itself.
- Check the frequency before you order: Ecowitt does not pay the return shipping if you choose the wrong one.
- The display is also sold as HP2560_C. That last C is part of the model name, not the frequency.
- The Shelly version uses Zigbee and Bluetooth, so you don't have to choose a frequency.

Source: [Ecowitt: how to choose the right radio frequency](https://shop.ecowitt.com/blogs/must-read/how-to-choose-the-right-radio-frequency-for-your-first-or-existing-ecowitt-device).

## Differences between the models

| | Shelly WS90 (Zigbee) | WS90 (original, sensor only) | GW2001 | HP2564 |
|---|---|---|---|---|
| Contains | WS90 sensor | WS90 sensor | WS90 + GW2000 gateway | WS90 + HP2560 display/gateway |
| Sensors | 7-in-1 plus air pressure | 7-in-1 | 7-in-1 | 7-in-1 |
| Air pressure measured by | The outdoor unit | The gateway or display | The GW2000 gateway | The HP2560 display |
| Radio to hub | Zigbee (and Bluetooth) | 868&nbsp;MHz | 868&nbsp;MHz | 868&nbsp;MHz |
| Range | Moderate | Very long | Very long | Very long |
| Extra hub needed | No, your Zigbee coordinator | Yes, GW2000 or HP2560 | Included | Included |
| Home Assistant integration | Zigbee2MQTT / ZHA | Ecowitt integration via a gateway | Ecowitt integration | Ecowitt integration |
| Works with Ecowitt gateways | No | Yes | Yes | Yes |
| Attach Ecowitt sensors (e.g. WH51 soil moisture) | No, the WS90 cannot receive them | Yes, via the gateway | Yes, via the GW2000 | Yes, via the HP2560 |
| Screen | No | No | No | 7" display |

Wind, rain, temperature, humidity, light and UV have the same ranges and accuracy in all four, so those measurements are comparable. The biggest difference is the way the data reaches Home Assistant.

### Adding other Ecowitt sensors (WH51 soil moisture and more)

The WS90 only transmits its own readings, it cannot receive anything. Other Ecowitt sensors, such as the WH51 wireless soil moisture sensor, also transmit on the 868&nbsp;MHz Ecowitt radio and are received by the Ecowitt gateway or display, not by the WS90.

- **GW2001 / HP2564 / original WS90 with a GW2000 or HP2560**: compatible. Pair the WH51 (or other Ecowitt sensors) with the gateway or display, next to the WS90. The Ecowitt integration in Home Assistant then shows them all.
- **Shelly WS90 (Zigbee)**: not compatible. It has a Zigbee/Bluetooth module instead of the 868&nbsp;MHz radio and does not work with Ecowitt gateways, so a WH51 cannot be connected to it. If you want a soil sensor in a Zigbee setup, use a Zigbee soil sensor instead, see the [soil sensor buy tips](/buy/zigbee_outdoor_soil_sensor).

So if you plan to expand with more Ecowitt sensors later, choose an Ecowitt gateway (GW2001 or HP2564) over the Shelly version.

### Measurements compared

The Shelly version measures practically the same as the original:

| Measurement | Shelly Zigbee | Ecowitt via gateway |
|---|---|---|
| Temperature, humidity | Yes | Yes |
| Air pressure | Yes, in the outdoor unit | Yes, measured by the gateway or display |
| Dew point | Yes (calculated by Zigbee2MQTT) | Yes |
| Wind speed, gusts, direction | Yes | Yes |
| Rain amount and rain status | Yes | Yes |
| UV index | Yes | Yes |
| Light (lux) | Yes | Yes |
| Solar radiation (W/m²) | Not as separate value | Yes |
| Battery and capacitor voltage | Yes | Yes |

Lux and W/m² are not the same thing. If you need solar radiation in W/m², local storage on the gateway or the Ecowitt expansion options (more sensors), choose an Ecowitt gateway such as the GW2000 (or its successors GW3000/GW3001) instead. For a plain Home Assistant setup with a Zigbee network, the Shelly version is the logical choice: no gateway, no Ecowitt cloud account, everything local.

### Home Assistant integration

The original Ecowitt models need an extra integration in Home Assistant: the Ecowitt integration, which receives the data that the GW2000 or HP2560 pushes to Home Assistant. It works, but needs setting up on the gateway. The Shelly Zigbee version shows up like any other Zigbee device. The Shelly version is not compatible with Ecowitt gateways or displays ([Ecowitt](https://shop.ecowitt.com/collections/ecowitt-ws90-powered-by-shelly/products/ecowitt-ws90-7-in-1-weather-station-powered-by-shelly)), so pick one family.

## Price difference: the extra hub

- The Shelly Zigbee version costs about €213-218 in Europe ([smart-home.shopping](https://smart-home.shopping/products/shelly-ecowitt-zigbee-weather-station-anemometer-rain-gauge-ws90)) and roughly $147-210 in the US ([Shelly US](https://us.shelly.com/products/ecowitt-ws90-7-in-1-weather-station)). It needs nothing more if you already have a Zigbee network.
- With the original Ecowitt WS90 you must also buy a receiver, a GW2000 gateway or the HP2560 display. That is why the GW2001 and HP2564 bundles exist. The bundle price is the sensor plus that hub, so the original is only cheaper when you find a good bundle deal.
- The HP2564 costs more than the GW2001 because of the screen. Skip it if you only use Home Assistant dashboards.

Prices change often, so check the shop links for the current price.

---
## Videos

Video with the Ecowitt Wittboy functionalities:

[![Ecowitt Weather Station](https://img.youtube.com/vi/1zMqGfrySnc/0.jpg)](https://www.youtube.com/watch?v=1zMqGfrySnc "Ecowitt Weather Station")

Video with the Ecowitt Wittboy review:

[![Ecowitt Weather Station](https://img.youtube.com/vi/lz2TipTphbc/0.jpg)](https://www.youtube.com/watch?v=lz2TipTphbc&t=201s "Ecowitt Weather Station")

---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_faq">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg" alt="Shelly Ecowitt WS90 weather station FAQ" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">FAQ</span><strong>Shelly Ecowitt WS90 FAQ</strong><p>Short answers about the models, Home Assistant, batteries, mounting and firmware.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_tablet_in_kiosk_mode">
<img src="/homeassistant/images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png" alt="Home Assistant dashboard: on a tablet in Kiosk mode" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard: on a tablet in Kiosk mode</strong><p>Guide on how to show your Home Assistant dashboard on a tablet in kiosk mode with Fully Kiosk Browser</p></div>
</a>
<a class="hp-card hp-tile" href="/ideas/home_automation_ideas">
<img src="/ideas/images/idea.png" alt="Home automation ideas" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Ideas</span><strong>Home automation ideas</strong><p>Ideas for outside, like closing the sunscreen when it is too windy.</p></div>
</a>
</div>

<hr class="hp-divider">

## More buy tips

<a class="hp-card hp-mini hp-mini-index hp-mini-wide" href="smart_home_best_buy_tips#outdoor-sensors"><strong>&larr; Best Buy Tips</strong><span>To the Best Buy Tips overview page</span></a>

<div class="hp-related">
<a class="hp-card hp-mini" href="zigbee_outdoor_temperature_sensor"><strong>Waterproof temperature sensor</strong><span>Measure the outdoor temperature and humidity.</span></a>
<a class="hp-card hp-mini" href="zigbee_outdoor_lights"><strong>Outdoor lights</strong><span>Spotlights, floodlights and LED strips for your garden.</span></a>
<a class="hp-card hp-mini" href="zigbee_outdoor_soil_sensor"><strong>Soil sensor</strong><span>Know if your garden plants have enough water.</span></a>
<a class="hp-card hp-mini" href="zigbee_outdoor_socket"><strong>Outdoor socket</strong><span>Water-resistant smart sockets with power measurement.</span></a>
<a class="hp-card hp-mini" href="zigbee_air_quality_sensor"><strong>Air quality sensor</strong><span>Measure CO2, VOC and other air quality values.</span></a>
<a class="hp-card hp-mini" href="zigbee_light_sensor"><strong>Light intensity sensor</strong><span>Measure daylight to switch lights at the right moment.</span></a>
</div>
