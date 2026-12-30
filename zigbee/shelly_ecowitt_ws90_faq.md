---
title: "Shelly Ecowitt WS90 weather station FAQ"
description: "Short answers about the Shelly Ecowitt WS90 Zigbee weather station: models, price, Home Assistant, Zigbee2MQTT, pairing, batteries, mounting and firmware."
category: Zigbee
tags: [weather, FAQ]
image: /zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg
permalink: /zigbee/shelly_ecowitt_ws90_faq
last_modified_at: 2026-12-30
faq:
  - group: "Basics"
    items:
      - q: "What is the Shelly Ecowitt WS90?"
        a: "The Shelly Ecowitt WS90 is a solar powered 7-in-1 outdoor weather station with Zigbee and Bluetooth. It measures temperature, humidity, wind, rain, light, UV and air pressure. Ecowitt builds the station and Shelly provides the wireless chip."
      - q: "What is the difference between the Shelly WS90 and the original Ecowitt WS90?"
        a: "The wireless connection is the main difference between the Shelly WS90 and the original Ecowitt WS90. The Shelly version uses Zigbee and Bluetooth, the original Ecowitt WS90 uses a radio signal to an Ecowitt gateway or display. The measurements are practically the same, see the [comparison of all WS90 models](/buy/zigbee_weather_station#differences-between-the-models)."
      - q: "Does the Shelly WS90 work with an Ecowitt gateway or display?"
        a: "No, the Shelly WS90 does not work with Ecowitt gateways or displays. You also cannot connect other Ecowitt sensors to it, such as the WH51 soil moisture sensor. Use a [Zigbee soil sensor](/buy/zigbee_outdoor_soil_sensor) instead."
  - group: "Models and prices"
    items:
      - q: "What is the difference between the WS90, GW2001 and HP2564?"
        a: "The WS90 is only the outdoor sensor. The GW2001 is a bundle of the WS90 with the GW2000 gateway, and the HP2564 is a bundle of the WS90 with the HP2560, a 7 inch display that is also the gateway."
      - q: "Which WS90 version is best for Home Assistant?"
        a: "Choose the Shelly WS90 if you already have a Zigbee network: it needs no gateway and no Ecowitt cloud account. Choose an original Ecowitt model with a gateway if you want to add more Ecowitt sensors, need solar radiation in W/m², or want a very long wireless range."
      - q: "Do you need an extra hub for the WS90?"
        a: "The Shelly WS90 only needs a Zigbee coordinator. The original Ecowitt WS90 always needs an Ecowitt receiver, such as the GW2000 gateway or the HP2560 display. These are included in the GW2001 and HP2564 bundles."
      - q: "How much does the Shelly WS90 cost?"
        a: "The Shelly WS90 costs about €213 to €218 in Europe and roughly $147 to $210 in the US. Prices change often, so check the [shop links](/buy/zigbee_weather_station) for the current price."
      - q: "Which radio frequency do you need for the original Ecowitt WS90?"
        a: "For the original Ecowitt WS90, use 868 MHz in Europe, 915 MHz in North America and 433 MHz in most other regions, such as Australia. The sensor and the gateway must use the same frequency. The Shelly WS90 uses Zigbee and Bluetooth, so you don't have to choose a frequency. See the [frequency per region](/buy/zigbee_weather_station#radio-frequency-per-region)."
  - group: "Measurements"
    items:
      - q: "Is the Shelly WS90 as accurate as the original Ecowitt WS90?"
        a: "Yes, the Shelly WS90 is as accurate as the original Ecowitt WS90: wind, rain, temperature, humidity, light and UV have the same ranges and accuracy in both versions. See the [comparison of the measurements](/buy/zigbee_weather_station#measurements-compared)."
      - q: "Does the WS90 measure air pressure?"
        a: "The Shelly WS90 measures air pressure in the outdoor station itself. The original Ecowitt WS90 does not, there the gateway or display measures it."
      - q: "Does the Shelly WS90 measure solar radiation?"
        a: "No, the Shelly WS90 does not measure solar radiation as a separate value. It gives the light intensity in lux and the UV index. For solar radiation in W/m² you need the original Ecowitt version with a gateway."
  - group: "Home Assistant and Zigbee2MQTT"
    items:
      - q: "Does the Shelly WS90 work with Home Assistant?"
        a: "Yes, the Shelly WS90 works with Home Assistant through Zigbee2MQTT. All values become separate sensors. You don't need an extra integration or an Ecowitt cloud account."
      - q: "How do you pair the Shelly WS90 with Zigbee2MQTT?"
        a: "Allow new devices to join in Zigbee2MQTT and press the CAL button on the WS90 twice. The pairing mode is then active for 3 minutes."
      - q: "Which values does the WS90 show in Zigbee2MQTT?"
        a: "The WS90 shows temperature, humidity, air pressure, wind speed, gust speed, wind direction, rain, light intensity, UV index and the battery and capacitor voltage. Zigbee2MQTT also calculates values such as dew point, feels-like temperature and rain rate. See the [full list with units and examples](/zigbee/shelly_ecowitt_ws90_weather_station#values)."
      - q: "Can the WS90 predict the weather?"
        a: "No, the WS90 only measures the current weather. Combine it with an online weather service to show a forecast, see the [weather dashboard examples](/homeassistant/homeassistant_dashboard_weather)."
  - group: "Power and batteries"
    items:
      - q: "Does the WS90 need batteries or wall power?"
        a: "The WS90 doesn't need wall power. It runs on its solar panel, with two AA batteries as backup. The batteries are also needed to start the station the first time."
        image: /zigbee/images_weather_station/ws90_batteries.jpg
        image_alt: "Two AA batteries in the battery compartment of the WS90 weather station, below the north arrow"
        image_caption: "the two AA batteries go in the compartment below the north arrow"
      - q: "Which batteries are best for the WS90?"
        a: "Use two non-rechargeable lithium AA batteries in the WS90. Ecowitt advises against rechargeable NiMH and NiCd batteries, and alkaline batteries can leak when the heater is used."
      - q: "How long do the WS90 batteries last without sun?"
        a: "Ecowitt estimates that the WS90 batteries last 3 to 4 months in dry weather and 1 to 2 months with continuous rain, when there is no sunlight at all. With enough sun, the station runs on solar energy."
      - q: "Why does the WS90 battery show 0%?"
        a: "Zigbee2MQTT only knows the battery level of the WS90 after the station has sent it, so the value can be 0 or outdated until then. Check the voltage value too: at about 3100 mV the batteries are fine. See [how to read the battery value again](/zigbee/shelly_ecowitt_ws90_weather_station#battery-shows-0)."
      - q: "Does the WS90 work in snow and frost?"
        a: "Yes, the WS90 works in snow and frost, but Ecowitt recommends the optional 12 V power supply in regions with snow. It powers the built-in heater, which turns on below 0 °C and melts snow and ice around the wind sensor. The heater does not heat the rain sensor."
  - group: "Mounting"
    items:
      - q: "Which pole size fits the WS90?"
        a: "The WS90 fits on a pole with an outer diameter of 25 mm (1 inch). The pole slides into the hole at the bottom of the WS90 and is fixed with a bolt. See the [mounting tips](/zigbee/shelly_ecowitt_ws90_weather_station#mounting-pole)."
        image: /zigbee/images_weather_station/ws90_with_holder.jpg
        image_alt: "WS90 weather station on a black curtain rod, held by a curtain rod bracket on a wooden post"
        image_caption: "my WS90 on a curtain rod, held by a curtain rod bracket"
      - q: "How do you keep birds off the WS90?"
        a: "To keep birds off the WS90, mount a ring with metal spikes around the top of the station. A sitting bird or its droppings can affect the rain, light and UV measurements and the solar charging. See the [bird spike ring](/zigbee/shelly_ecowitt_ws90_weather_station#bird-spike-ring)."
      - q: "What is the antenna-like part at the bottom of the WS90?"
        a: "The antenna-like part at the bottom of the WS90 is not an antenna, but a short cable with a waterproof connector for the optional 12 V power supply. You don't need it when the station runs on solar and batteries."
  - group: "Firmware"
    items:
      - q: "How do you update the firmware of the Shelly WS90?"
        a: "Update the firmware of the Shelly WS90 over Bluetooth with the Shelly BLE Debug app on your phone, close to the station. The Shelly Smart Control app also works, but needs a Bluetooth gateway. Updates over Zigbee are not supported yet. See the [steps for the update](/zigbee/shelly_ecowitt_ws90_weather_station#update-with-the-shelly-ble-debug-app)."
      - q: "Why does Zigbee2MQTT show the old firmware version after an update?"
        a: "Zigbee2MQTT shows the WS90 firmware version that was stored at the last interview, so the update itself did not fail. Start a new interview on the About tab of the device to read the current version. See [how to start an interview](/zigbee/shelly_ecowitt_ws90_weather_station#sync-the-firmware-version-with-an-interview)."
---

# Shelly Ecowitt WS90 weather station FAQ

<div style="float:right; margin-left:20px; max-width:150px">
<a href="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.avif">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.avif" width="100%" alt="Shelly Ecowitt WS90 Zigbee weather station">
</a>
<em style="display:block; text-align:center">the Shelly Ecowitt WS90</em>
</div>

**The Shelly Ecowitt WS90 is a solar powered 7-in-1 weather station that works locally with Home Assistant over Zigbee, without an Ecowitt gateway or cloud account.**

Here you find short answers to common questions about this station. I use it myself. All the details, my own measurements and the step-by-step guides are on the [main WS90 page](/zigbee/shelly_ecowitt_ws90_weather_station).

---
## Specifications

| Specification       | Shelly Ecowitt WS90                                             |
|:--------------------|:----------------------------------------------------------------|
| Measures            | Temperature, humidity, wind, rain, light, UV and air pressure   |
| Connection          | Zigbee and Bluetooth                                            |
| Power               | Solar panel, with two AA lithium batteries as backup            |
| Optional power      | 12 V power supply, also for the heater                          |
| Pole diameter       | 25 mm (1 inch)                                                  |
| Home Assistant      | Yes, via Zigbee2MQTT                                            |
| Ecowitt gateway     | Not needed and not compatible                                   |
| Firmware updates    | Over Bluetooth with a Shelly app                                |
| Pairing             | Press the CAL button twice                                      |

---
## Models compared

|                          | Shelly WS90              | Ecowitt WS90            | Ecowitt GW2001        | Ecowitt HP2564        |
|:-------------------------|:-------------------------|:------------------------|:----------------------|:----------------------|
| Contains                 | Sensor                   | Sensor                  | Sensor and gateway    | Sensor and display    |
| Connection               | Zigbee and Bluetooth     | Ecowitt radio           | Ecowitt radio         | Ecowitt radio         |
| Extra hub needed         | Only a Zigbee coordinator | Yes, GW2000 or HP2560  | Included              | Included              |
| Wireless range           | Moderate                 | Very long               | Very long             | Very long             |
| Air pressure measured by | The outdoor station      | The gateway or display  | The gateway           | The display           |
| Other Ecowitt sensors    | No                       | Yes, via the gateway    | Yes                   | Yes                   |
| Screen                   | No                       | No                      | No                    | 7 inch display        |

All the details and shop links are on the [weather stations buy tips](/buy/zigbee_weather_station) page.

{% include faq.html %}

---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_weather_station">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90 weather station</strong><p>The complete guide: use cases, power, mounting, Zigbee2MQTT values and firmware updates.</p></div>
</a>
<a class="hp-card hp-tile" href="/buy/zigbee_weather_station">
<img src="/buy/images_weather/ecowitt_display.avif" alt="Ecowitt weather station with display" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Best buy tips</span><strong>Weather stations - Best Buy Tips</strong><p>Comparison of all WS90 models and where to buy them.</p></div>
</a>
</div>
