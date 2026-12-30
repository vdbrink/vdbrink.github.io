---
title: "Smart Home - Best Buy Tips"
description: "Useful links to buy Zigbee sensors and other devices for your smart home automation with Home Assistant."
category: Buy tips
tags: [best buy tips, Zigbee, DIY, Christmas, hardware,sensor, outdoor, smart home, garden]
image: /buy/images_zigbee/zigbee_banner.png
permalink: /buy/smart_home_best_buy_tips
translations:
  en: /buy/smart_home_best_buy_tips
  nl: /buy/smart_home_best_buy_tips_nl
last_modified_at: 2026-12-30
---
{% capture imgBasket %}<img src="/buy/images/basket.png" alt="" style="margin-right:5px;margin-top:4px;padding-right:2px;float:left"/>{% endcapture %}

{% capture imgZ2M %} | <img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT" style="margin-right:5px;margin-top:4px;padding-right:2px;height:15px"/>{% endcapture %}

# Smart home - Best Buy Tips

<a href="/buy">
<img src="images_zigbee/zigbee_banner.png" alt="Smart Home Best Buy Tips banner"/>
</a>

<a href="/buy/smart_home_best_buy_tips_nl" hreflang="nl" lang="nl">Nederlandse versie van deze pagina.</a>

What is a smart home without digital ears and eyes? Sensors are the digital version of those.\
With the sensor data, you can make conditions, act on it and control other devices.

On this page you'll find the [sensors](#3-sensors-and-actuators), [actuators](#3-sensors-and-actuators) and other (Zigbee) home automation hardware you need to setup a smart home network.
I link mainly to products I use in my own home that has worked very reliably for me. I run my Zigbee network already since 2019 for 24/7 and most all sensors I bought over the years still running.
I don't have to worry about companies who stop their service and support for the devices because it all runs locally and it's totally indepent of any online service.

If you need some home automation inspiration, you can check my [home automation ideas](../ideas/home_automation_ideas) section!

> **_NOTE 1:_** Almost all hardware links I show are devices I also use myself.\
> Most of the links are affiliate links, You pay the normal price and also support my blog a bit.

> **_NOTE 2:_** I advise these products based on my personal experience.\
> I run my network with a CC2652 Zigbee adapter and Zigbee2MQTT.

---

## Table of Contents
<!-- TOC -->
* [What you need](#what-you-need)
* [1. Server](#1-server)
* [2. Protocol and dongle](#2-protocol-and-dongle)
  * [Zigbee coordinator](#zigbee-coordinator)
* [3. Sensors and actuators](#3-sensors-and-actuators)
  * [Contact sensor](#contact-sensor)
  * [Motion sensor](#motion-sensor)
  * [Presence detection sensor](#presence-detection-sensor)
  * [Pressure sensor](#pressure-sensor)
  * [Temperature sensor](#temperature-sensor)
  * [USB adapter switch](#usb-adapter-switch)
  * [Light intensity sensor](#light-intensity-sensor)
  * [Leak sensor](#leak-sensor)
  * [Smoke detector](#smoke-detector)
  * [Vibration sensor](#vibration-sensor)
  * [Lights](#lights)
  * [Buttons](#buttons)
  * [Smart socket](#smart-socket)
  * [Power strip](#power-strip)
  * [Infrared remote control](#infrared-remote-control)
  * [Radiator thermostat](#radiator-thermostat)
  * [Smart curtains](#smart-curtains)
  * [Plant soil sensor](#plant-soil-sensor)
* [Outdoor sensors](#outdoor-sensors)
  * [Waterproof contact sensor](#waterproof-contact-sensor)
  * [Waterproof temperature sensor](#waterproof-temperature-sensor)
  * [Weather stations](#weather-stations)
  * [Outdoor lights](#outdoor-lights)
  * [Soil sensor](#soil-sensor)
  * [Outdoor socket](#outdoor-socket)
* [4. Power and accessories](#4-power-and-accessories)
  * [Batteries](#batteries)
  * [Cables](#cables)
  * [Power adapters](#power-adapters)
  * [Battery powered with PIR](#battery-powered-with-pir)
* [ESPHome DIY sensors](#esphome-diy-sensors)
* [Related articles](#related-articles)
<!-- TOC -->

---

## What you need

A smart home is built in layers. Each layer needs its own hardware, and each one builds on the layer above it:

<div class="hp-flow-steps">
<a class="hp-card" href="#1-server"><strong>Server</strong><span>Where your automations run</span><img src="/homeassistant/images_hardware/beelink_front_back.jpg" alt="Beelink mini PC, front and back" loading="lazy" style="margin-top:auto"></a>
<a class="hp-card" href="#2-protocol-and-dongle"><strong>Protocol + dongle</strong><span>How devices talk to the server</span><img src="/buy/images_zigbee/sonoff_zbdongle-e.webp" alt="Sonoff ZBDongle-E Zigbee USB dongle" loading="lazy" style="margin-top:auto"></a>
<a class="hp-card" href="#3-sensors-and-actuators"><strong>Sensors and actuators</strong><span>The eyes, ears and hands</span><img src="/buy/images_zigbee/zigbee_contact_sensor_aqara.webp" alt="Aqara Zigbee contact sensor" loading="lazy" style="margin-top:auto"></a>
<a class="hp-card" href="#4-power-and-accessories"><strong>Power and accessories</strong><span>Batteries, cables and adapters</span><img src="/buy/images_diy/usb_power_charger.png" alt="USB power charger" loading="lazy" style="margin-top:auto"></a>
</div>

---

## 1. Server

Everything starts with a local always-on computer, which runs your applications to control your home automations.
It runs locally in your own home and it the brain of your home automations.

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_hardware">
<img src="/homeassistant/images_hardware/beelink_front_back.jpg" alt="Which hardware to run Home Assistant on?" loading="lazy">
<div class="hp-tile-body"><strong>Which hardware to run Home Assistant on?</strong><p>I explain which options are available and clarify common terms, so you can make a good choice.</p><span class="hp-more">Read more about the hardware &rarr;</span></div>
</a>
</div>

<p class="hp-flow-arrow">&darr;</p>

---

## 2. Protocol and dongle

On the market, there are different protocols to create a smart home network, like Zigbee, Thread, WiFi, Bluetooth, Z-Wave and Matter.
You can use different protocols next to each other. I chose one protocol: Zigbee (and some via wifi for [ESPs](/esphome)).

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="zigbee_why">
<img src="images_zigbee/zigbee.jpg" alt="zigbee" loading="lazy">
<div class="hp-tile-body"><strong>What is Zigbee?</strong><p>Zigbee is a low-power wireless mesh network for smart home devices. Every Zigbee device works in your network regardless of the manufacturer, locally and without the internet. A cheap dongle on your server is all you need to start.</p><span class="hp-more">Why I chose Zigbee &rarr;</span></div>
</a>
</div>

### Zigbee coordinator

The dongle (coordinator) connects your server with all the Zigbee devices. It's the heart of your Zigbee network.
In my setup, a Zigbee2MQTT instance on my home server talks via this stick to all my devices.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile hp-preferred">
<a href="https://slae.sh/projects/cc2652/" target="_blank"><img src="/buy/images_zigbee/slaesh_zigbee_stick_CC2652RB.jpg" alt="Slaesh's CC2652RB stick" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">My used dongle</span><strong>Slaesh's CC2652RB stick</strong>
<p>I my Zigbee network 24/7 since 2020 with the same Slaesh stick. My network has grown to 140+ devices, and it still runs fast and reliable.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://slae.sh/projects/cc2652/" target="_blank">Slae website</a> | <a href="https://www.zigbee2mqtt.io/guide/adapters/zstack.html" target="_blank">Zigbee2MQTT</a></p></div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_omBbJGj" target="_blank"><img src="/buy/images_zigbee/sonoff_zbdongle-e.webp" alt="Sonoff ZBDongle-E Plus" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Popular</span><strong>Sonoff ZBDongle-E Plus</strong>
<p>A coordinator that many people are very happy with.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_omBbJGj" target="_blank">AliExpress</a> | <a href="https://amzn.to/3RhO53N#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3OkLelX#ad" target="_blank">Amazon</a> | <a href="https://www.zigbee2mqtt.io/guide/adapters/zstack.html" target="_blank">Zigbee2MQTT</a></p></div>
</div>
<div class="hp-card hp-tile">
<a href="https://www.home-assistant.io/connect/zbt-2/" target="_blank"><img src="/buy/images_zigbee/ha_connect_zbt2.jpg" alt="Home Assistant Connect ZBT-2" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Nabu Casa</span><strong>Home Assistant Connect ZBT-2</strong>
<p>From Nabu Casa, the makers of Home Assistant. A dongle with Zigbee or Thread support.</p>
<p class="hp-store-links"><a href="https://www.home-assistant.io/connect/zbt-2/" target="_blank">Home Assistant Connect</a></p></div>
</div>
<div class="project-card" style="grid-column:1/-1; background:#fff; position:relative">
<img src="/buy/images_zigbee/usb_a_extension_cable.webp" alt="USB-A extension cable" loading="lazy">
<div class="hp-tile-body" style="flex:1;min-width:0"><span class="hp-chip" style="font-size:0.72em">Improve range</span><strong>USB-A extension cable</strong>
<p>To avoid interference with Bluetooth or WiFi, move the stick away from the server. This is recommended for every stick.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="" style="width:16px;height:auto"><a href="https://s.click.aliexpress.com/e/_oFCMjGU" target="_blank">AliExpress</a> | <a href="https://amzn.to/4cOv6q9#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3V2q9Rk#ad" target="_blank">Amazon</a></p></div>
</div>
</div>

<p class="hp-flow-arrow">&darr;</p>

---

## 3. Sensors and actuators

Now your network is ready, you can add devices. Sensors give your server information, actuators like lights and sockets act on it.
This is the hardware I advise, mostly based on my personal experience with it. Grouped per type.

### Contact sensor

Detect open and closed doors, windows and drawers. For outside, see the [waterproof contact sensor](#waterproof-contact-sensor).

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3udT3zH" target="_blank"><img src="/buy/images_zigbee/zigbee_contact_sensor_aqara.webp" alt="Zigbee Contact sensor - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Best option</span><strong>Zigbee Contact sensor - Aqara</strong>
<p>aka T1. They are small and have a long battery life.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3udT3zH" target="_blank">AliExpress</a> | <a href="https://amzn.to/3R03iGC#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3Dnl1kK#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/MCCGQ11LM.html" target="_blank">MCCGQ11LM</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4ara5aH" target="_blank"><img src="/buy/images_zigbee/zigbee_contact_sensor.webp" alt="Zigbee Contact sensor - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Cheaper option</span><strong>Zigbee Contact sensor - Tuya</strong>
<p>Small and cheaper.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c4ara5aH" target="_blank">AliExpress</a> | <a href="https://amzn.to/4eokjEj#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4swcmAw#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/ZD08.html" target="_blank">ZD08</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3PaIIKN" target="_blank"><img src="/buy/images_zigbee/z2m/ZD06.png" alt="Zigbee Contact sensor 2xAAA powered - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">2xAAA battery option</span><strong>Zigbee Contact sensor 2xAAA powered - Tuya</strong>
<p>Battery powered, bigger, cheaper.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3PaIIKN" target="_blank">AliExpress</a> | <a href="https://amzn.to/4tT6bHW#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3GJdFKq#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/ZD06.html" target="_blank">ZD06</a></p>
</div>
</div>
</div>

### Motion sensor

Trigger lights and alerts when someone moves.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3fNxtbf" target="_blank"><img src="/buy/images_zigbee/human_presence_sensor.avif" alt="Zigbee Human motion + presence + lux sensor - Hoazee" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee Human motion + presence + lux sensor - Hoazee</strong>
<p>Combines PIR, mmWave radar and a light sensor. Also detects people who sit still. Runs on 2x AAA.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3fNxtbf" target="_blank">AliExpress</a> | <a href="https://amzn.to/42aE8HW#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/46H1JBL#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/ZG-204ZM.html" target="_blank">ZG-204ZM</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3tkjvQ5" target="_blank"><img src="../ideas/images/motion_sensor.png" alt="Zigbee motion sensor beam, WITH LIGHT SENSOR - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Best option</span><strong>Zigbee motion sensor beam, WITH LIGHT SENSOR - Aqara</strong>
<p>Fast and reliable. Looks in one direction, and with the stand you can aim it precisely.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3tkjvQ5" target="_blank">AliExpress</a> | <a href="https://amzn.to/4tcin5k#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4mK01ph#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/RTCGQ11LM.html" target="_blank">RTCGQ11LM / P1</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4CYStNH" target="_blank"><img src="/buy/images_zigbee/z2m/RTCGQ01LM.jpg" alt="Zigbee motion sensor beam - Xiaomi" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Alternative option</span><strong>Zigbee motion sensor beam - Xiaomi</strong>
<p>Also looks in one direction, but without the light sensor.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c4CYStNH" target="_blank">AliExpress</a> | <a href="https://amzn.to/4kUzGUw#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/RTCGQ01LM.html" target="_blank">RTCGQ01LM</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c2R8wwNb" target="_blank"><img src="/buy/images_zigbee/zigbee_motion_all_directions.webp" alt="Zigbee motion sensor all directions - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">All direction option</span><strong>Zigbee motion sensor all directions - Tuya</strong>
<p>Stick it in the center of the ceiling and it sees the whole room.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c2R8wwNb" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/IH012-RT01.html" target="_blank">IH012-RT01</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3xcbfC7" target="_blank"><img src="/buy/images_zigbee/zigbee_motion_pir.jpg" alt="Zigbee / WiFi motion sensor PIR, AAA powered - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">2xAAA battery option</span><strong>Zigbee / WiFi motion sensor PIR, AAA powered - Tuya</strong>
<p>Cheaper PIR sensor on two AAA batteries, also available with WiFi.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3GftxMT" target="_blank">AliExpress</a> | <a href="https://amzn.to/4dhkbFv#ad" target="_blank">Amazon US</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/ZP01.html" target="_blank">ZP01</a></p>
</div>
</div>
</div>

### Presence detection sensor

Detect people, even when they sit still.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://amzn.to/48qWsyY#ad" target="_blank"><img src="/buy/images_zigbee/aqara_fp300.avif" alt="Zigbee or Thread (Matter) - Aqara FP300" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Best option</span><strong>Zigbee or Thread (Matter) - Aqara FP300</strong>
<p>The Aqara FP300 is a new battery-powered sensor with PIR and mmWave radar. It can detect people up to 6 meters away and also measures light, temperature, and humidity. It can be configured with multiple zones where you can detect people.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://amzn.to/48qWsyY#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/PS-S04D.html" target="_blank">FP300</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_oEbnm2m" target="_blank"><img src="/buy/images_zigbee/mmwave_motion_sensor.jpg" alt="Zigbee / WiFi human Presence detection sensor" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Cheaper option</span><strong>Zigbee / WiFi human Presence detection sensor</strong>
<p>USB power presence sensor to detect also still sitting persons up to 7m.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_oEbnm2m" target="_blank">AliExpress</a> | <a href="https://amzn.to/4dlxvIY#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3Zi5pay#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/ZY-M100-24G.html" target="_blank">ZY-M100-24G</a></p>
</div>
</div>
</div>

### Pressure sensor

Detect weight on a chair, bed or mat.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4bqlnbj" target="_blank"><img src="/buy/images_zigbee/pressure_sensor.avif" alt="Zigbee pressure sensor - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee pressure sensor - Tuya</strong>
<p>Thin, flexible strip with multiple pressure points. Battery: CR2032.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c4bqlnbj" target="_blank">AliExpress</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3k6qjLH" target="_blank"><img src="/buy/images_zigbee/pressure_mat_larger.png" alt="Alternative: larger Zigbee pressure mat sensor - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Alternative: larger Zigbee pressure mat sensor - Tuya</strong>
<p>A mat instead of a strip, to cover a larger surface.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3k6qjLH" target="_blank">AliExpress</a> | <a href="https://amzn.to/4nglGHp#ad" target="_blank">Amazon US</a></p>
</div>
</div>
</div>

### Temperature sensor

Temperature and humidity for every room. For outside, see the [waterproof temperature sensor](#waterproof-temperature-sensor).

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3qxoNPD" target="_blank"><img src="/buy/images_zigbee/zigbee_temperature_humidity_sensor_aqara.webp" alt="Zigbee temperature and humidity sensor - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Best option</span><strong>Zigbee temperature and humidity sensor - Aqara</strong>
<p>Reliable for years. Measures also air pressure. Battery: CR2032.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3qxoNPD" target="_blank">AliExpress</a> | <a href="https://amzn.to/4ekFk2A#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3V2h0YX#ad" target="_blank">Amazon</a> | <a href="https://www.banggood.com/Aqara-Temperature-Sensor-Smart-Zigbe-Air-Pressure-Humidity-Environment-Sensor-Remote-Control-for-XiaoMi-Home-Homekit-p-2004763.html?warehouse=CN&ID=0&p=IF081412102025201707&custlinkid=3958785" target="_blank">BangGood</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/WSDCGQ11LM.html" target="_blank">WSDCGQ11LM</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3i0b829" target="_blank"><img src="/buy/images_zigbee/z2m/RSH-HS06.jpg" alt="Zigbee temperature and humidity sensor - Tuya / Thirdreality" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Cheaper option</span><strong>Zigbee temperature and humidity sensor - Tuya / Thirdreality</strong>
<p>Cheaper alternative to the Aqara, for temperature and humidity.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3i0b829" target="_blank">AliExpress</a> | <a href="https://amzn.to/427r9Xp#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4cuvcBp#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/RSH-HS06.html" target="_blank">RSH-HS06</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3ocEEeT" target="_blank"><img src="/buy/images_zigbee/z2m/WSD500A.jpg" alt="Zigbee / WiFi temperature and humidity sensor 2xAAA powered - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">2xAAA battery option</span><strong>Zigbee / WiFi temperature and humidity sensor 2xAAA powered - Tuya</strong>
<p>Battery powered, bigger, cheaper. This sensor can be converted into an <a href="/zigbee/zigbee_outlet_sensor">outlet sensor</a>.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3ocEEeT" target="_blank">AliExpress</a> | <a href="https://amzn.to/4t87Isj#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4lfjVI5#ad" target="_blank">Amazon</a> | <a href="https://s.click.aliexpress.com/e/_c3ocEEeT" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/WSD500A.html" target="_blank">WSD500A</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_oBX1DMr" target="_blank"><img src="/buy/images_zigbee/display_temp_hum.avif" alt="Zigbee / WiFi temperature and humidity sensor 2xAAA powered with display." loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">With display option</span><strong>Zigbee / WiFi temperature and humidity sensor 2xAAA powered with display.</strong>
<p>The width is 7 cm and the height is 2,6 cm. Model: ZY-TH01Pro</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_oBX1DMr" target="_blank">AliExpress</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c43N021R" target="_blank"><img src="/buy/images_zigbee/temperature_humidity_sensor_eink_display.avif" alt="Zigbee temperature and humidity sensor with a bright e-ink display." loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">With e-ink display option</span><strong>Zigbee temperature and humidity sensor with a bright e-ink display.</strong>
<p>Shows the values on an easy to read e-ink screen.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c43N021R" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/SNZB-02UL.html" target="_blank">SNZB-02UL</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3mRgyKj" target="_blank"><img src="/buy/images_zigbee/zigbee_water_temp.webp" alt="Zigbee water-resistant (IP65) aquarium/pool/bath water temperature sensor with a probe and display." loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee water-resistant (IP65) aquarium/pool/bath water temperature sensor with a probe and display - Sonoff</strong>
<p>I use it for my <a href="/projects/aquarium">aquarium</a>.<br>
Battery: CR2477.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3mRgyKj" target="_blank">AliExpress</a> | <a href="https://amzn.to/4utmSd1#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/44Unhd2#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/SNZB-02LD.html" target="_blank">SNZB-02LD</a></p>
</div>
</div>
</div>

### USB adapter switch

Switch USB powered devices on and off.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c38UUilJ" target="_blank"><img src="../zigbee/images_usb_switch/zigbee_usb_switch_three_ports.png" alt="Zigbee / WiFi USB adapter switch - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee / WiFi USB adapter switch - Tuya</strong>
<p>Available in 1-3 ports.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c38UUilJ" target="_blank">AliExpress</a> | <a href="https://amzn.to/4lL8Ijp#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TZ3000_mw1pqqqt.html" target="_blank">TZ3000</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://amzn.to/4n7AxnA#ad" target="_blank"><img src="/zigbee/images_usb_switch/zigbee_usb_adapter_front_back_a.avif" alt="Zigbee / WiFi USB adapter switch - Sonoff" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee / WiFi USB adapter switch - Sonoff</strong>
<p>Toggle power for USB devices by Sonoff.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://amzn.to/4n7AxnA#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4fcxpmu#ad" target="_blank">Amazon</a></p>
</div>
</div>
</div>

### Light intensity sensor

Measure daylight to switch lights at the right moment.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3oHoBsX" target="_blank"><img src="../ideas/images/lux_sensor.jpg" alt="Zigbee lux sensor - Aqara T1" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Best option</span><strong>Zigbee lux sensor - Aqara T1</strong>
<p>Very reliable, very long battery life, quick response on small light changes, more expensive.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3oHoBsX" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/GZCGQ11LM.html" target="_blank">GZCGQ11LM</a></p>
</div>
</div>
</div>

### Leak sensor

Get warned about water leaks early.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3QCb0sj" target="_blank"><img src="/buy/images_zigbee/aqara_leak_sensor.webp" alt="Leak sensor - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Best option</span><strong>Leak sensor - Aqara</strong>
<p>Small, completely water-resistant and with a very long battery life. More expensive, but very reliable.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3QCb0sj" target="_blank">AliExpress</a> | <a href="https://amzn.to/4eZBV9z#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3ZneX2Z#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/SJCGQ11LM.html" target="_blank">SJCGQ11LM</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3Su3S8r" target="_blank"><img src="/buy/images_zigbee/z2m/TS0207_water_leak_detector_1.jpg" alt="Zigbee leak sensor" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Cheaper option</span><strong>Zigbee leak sensor</strong>
<p>Another leak sensor is the one with a wire, this sensor itself isn't water-resistant, only the other end of the cable may become wet. This one runs on two common AAA batteries, which make the sensor fairly big but cheaper to buy.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3Su3S8r" target="_blank">AliExpress</a> | <a href="https://amzn.to/4whRnDQ#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TS0207_water_leak_detector_1.html" target="_blank">TS0207</a></p>
</div>
</div>
</div>

### Smoke detector

Get alerted at the first sign of smoke.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3ko1ro9" target="_blank"><img src="/buy/images_zigbee/smoke_detector.avif" alt="Zigbee smoke detector - Heiman" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee smoke detector - Heiman</strong>
<p>Battery: CR123A</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3ko1ro9" target="_blank">AliExpress</a> | <a href="https://amzn.to/4n6jJNv#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/HS1SA.html" target="_blank">HS1SA</a></p>
</div>
</div>
</div>

### Vibration sensor

Detect vibrations, shocks and knocks.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3JdAlpD" target="_blank"><img src="/buy/images_zigbee/zigbee_vibration_sensor.webp" alt="Zigbee vibration sensor - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee vibration sensor - Aqara</strong>
<p>Measures vibrations and rotations in the X, Y and Z directions.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3JdAlpD" target="_blank">AliExpress</a> | <a href="https://amzn.to/45nmTEz#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3OiAAvY#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/DJT11LM.html" target="_blank">DJT11LM</a></p>
</div>
</div>
</div>

### Lights

Bulbs, GU10 spots and LED strips.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3T9TMn5" target="_blank"><img src="/buy/images_zigbee/gu10_fullcolor.jpg" alt="Zigbee GU10 full color light with RGB, 5W, and an E14 fitting." loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee GU10 full color light with RGB, 5W, and an E14 fitting.</strong>
<p>Compact spot in full color. You can also use it as a <a href="/projects/smart_notification_light">notification light</a>.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3T9TMn5" target="_blank">AliExpress</a> | <a href="https://amzn.to/3PLzxcm#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4nyvcWC#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/CK-BL702-AL-01.html" target="_blank">CK-BL702-AL-01</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_oFxRuUw" target="_blank"><img src="/buy/images_zigbee/z2m/CK-BL702-AL-01.jpg" alt="Zigbee light bulb dimmable colored" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee light bulb dimmable colored</strong>
<p>Replaces a normal E27 bulb. Use the color to show different states.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_oFxRuUw" target="_blank">AliExpress</a> | <a href="https://amzn.to/4tc06oS#ad" target="_blank">Amazon US</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/CK-BL702-AL-01.html" target="_blank">CK-BL702-AL-01</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3IjR2O7" target="_blank"><img src="/buy/images_zigbee/bulb_socket.avif" alt="WiFi / Zigbee smart light bulb socket" loading="lazy"></a>
<div class="hp-tile-body"><strong>WiFi / Zigbee smart light bulb socket</strong>
<p>Screw it between the existing socket and the lamp, to make that lamp smart.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3IjR2O7" target="_blank">AliExpress</a> | <a href="https://amzn.to/3RhV9xi#ad" target="_blank">Amazon US</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_ookcWte" target="_blank"><img src="/buy/images_zigbee/z2m/TS0503B.jpg" alt="Zigbee RGB 5m LED strip" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee RGB 5m LED strip</strong>
<p>Also available in 10 meters, for indoor (IP20) or outdoor (IP65), with white or warm white.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_ookcWte" target="_blank">AliExpress</a> | <a href="https://amzn.to/48Cpaht#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3H5c0yN#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TS0503B.html" target="_blank">TS0503B</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_on0VP8A" target="_blank"><img src="/projects/images_bin_day/zigbee_rgb_led_strip.webp" alt="WiFi ESP32 WLED RGB 3-30m LED strip" loading="lazy"></a>
<div class="hp-tile-body"><strong>WiFi ESP32 WLED RGB 3-30m LED strip</strong>
<p>This one supports over 100 dynamic effects. These are controllable via the WLED API or app.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_on0VP8A" target="_blank">AliExpress</a></p>
</div>
</div>
</div>

### Buttons

Wall switches, dimmers and portable buttons.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3RiOyRP" target="_blank"><img src="/buy/images_zigbee/z2m/QBKG41LM.jpg" alt="Zigbee wall switch - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee wall switch - Aqara</strong>
<p>Double switch, left and right can be controlled separately. Requires a neutral wire.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3RiOyRP" target="_blank">AliExpress</a> | <a href="https://amzn.to/4cgAL6f#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/QBKG41LM.html" target="_blank">QBKG41LM</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4pcVDnh" target="_blank"><img src="/buy/images_zigbee/zigbee_moes_wall_switch.webp" alt="Zigbee wall switch - Moes" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee wall switch - Moes</strong>
<p>Double switch with adjustable backlight. A neutral wire is optional.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c4pcVDnh" target="_blank">AliExpress</a> | <a href="https://amzn.to/4uotc5i#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3GF13nC#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/ZS-EUB_2gang.html" target="_blank">ZS-EUB</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://www.ecodim.nl/nl/eco-dim07-zigbee-basic.html" target="_blank"><img src="/buy/images_zigbee/z2m/Eco-Dim.07_Eco-Dim.10.png" alt="ECO-DIM.07 LED dimmer press/turn 0-200W - EcoDim (manufacturer site with links to different shops)" loading="lazy"></a>
<div class="hp-tile-body"><strong>ECO-DIM.07 LED dimmer press/turn 0-200W - EcoDim</strong>
<p>Replaces an existing wall dimmer. Useful to make a group of dimmable GU10 spots smart.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://www.ecodim.nl/nl/eco-dim07-zigbee-basic.html" target="_blank">EcoDim site (links to different shops)</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/Eco-Dim.07_Eco-Dim.10.html" target="_blank">Eco-Dim.07</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://link.amazon/B0aCIhnWb" target="_blank"><img src="/buy/images_zigbee/shelly_dimmer_gen4.jpg" alt="Shelly Dimmer Gen4, Zigbee, WiFi and Matter (2-pack)" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Behind the switch</span><strong>Shelly Dimmer Gen4, Zigbee, WiFi and Matter (2-pack)</strong>
<p>Fits behind your existing switch, for dimmable LEDs up to 150 W. Also works without a neutral wire, but then needs a Shelly Bypass for loads below 20 W.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://link.amazon/B0aCIhnWb" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/S4DM-0A101WWL.html" target="_blank">S4DM-0A101WWL</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://amzn.to/4108Zri#ad" target="_blank"><img src="/buy/images_zigbee/ecodim07.webp" alt="ECO-DIM.01 LED dimmer press/turn 0-300W - EcoDim" loading="lazy"></a>
<div class="hp-tile-body"><strong>ECO-DIM.01 LED dimmer press/turn 0-300W - EcoDim</strong>
<p>Press and turn dimmer for dimmable LED lights, up to 300 W.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://amzn.to/4108Zri#ad" target="_blank">Amazon</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://www.ecodim.nl/nl/smart-led-dimmers-en-schakelaars/zigbee/" target="_blank"><img src="/buy/images_zigbee/ecodim07.webp" alt="Other EcoDim Zigbee devices - EcoDim" loading="lazy"></a>
<div class="hp-tile-body"><strong>Other EcoDim Zigbee devices - EcoDim</strong>
<p>Overview of all smart Zigbee dimmers and switches from EcoDim.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://www.ecodim.nl/nl/smart-led-dimmers-en-schakelaars/zigbee/" target="_blank">EcoDim site (links to different shops)</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_DF2oxu7" target="_blank"><img src="/buy/images_zigbee/z2m/WXKG11LM.jpg" alt="Zigbee button - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Best option</span><strong>Zigbee button - Aqara</strong>
<p>Supports single, double and long press.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_DF2oxu7" target="_blank">AliExpress</a> | <a href="https://amzn.to/4droHj8#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/WXKG11LM.html" target="_blank">WXKG11LM</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_on6fohX" target="_blank"><img src="/buy/images_zigbee/z2m/ZG-101ZL.jpg" alt="Small Zigbee button - Tuya / Loginovo" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Cheaper option</span><strong>Small Zigbee button - Tuya / Loginovo</strong>
<p>Small and cheaper. Supports single, double and long press.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_on6fohX" target="_blank">AliExpress</a> | <a href="https://amzn.to/4l6OrUs#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/ZG-101ZL.html" target="_blank">ZG-101ZL</a></p>
</div>
</div>
</div>

### Smart socket

Switch any plugged-in device and measure its power.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://www.banggood.com/custlink/33vjDy5OWw" target="_blank"><img src="../esphome/orcon_images/blitzwolf_shp-15_zigbee_socket.jpg" alt="Zigbee smart power socket with power measurement - BlitzWolf EU SHP-15" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee smart power socket with power measurement - BlitzWolf EU SHP-15</strong>
<p>I use this wide for monitoring all kinds of devices and/or toggle devices.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://www.banggood.com/custlink/33vjDy5OWw" target="_blank">BangGood</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TS011F_plug_3.html" target="_blank">TS011F_plug_3</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://link.amazon/B0fOXrBaq" target="_blank"><img src="/buy/images_zigbee/aqara_smart_plug_sp-euc01.webp" alt="Zigbee smart power socket with power measurement - Aqara SP-EUC01" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee smart power socket with power measurement - Aqara SP-EUC01</strong>
<p>EU plug that measures power, energy, voltage and current. With adjustable overload protection up to 2300 W.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://link.amazon/B0fOXrBaq" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/SP-EUC01.html" target="_blank">SP-EUC01</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://link.amazon/B0dm3ZlGe" target="_blank"><img src="/buy/images_zigbee/thirdreality_zigbee_smart_plug.jpg" alt="Zigbee smart plug with energy monitoring - ThirdReality 15A US outlet" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee smart plug with real-time energy monitoring, 15A outlet - Third Reality</strong>
<p>Popular in the US (US plug, 15 A).</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://link.amazon/B0dm3ZlGe" target="_blank">Amazon US</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/3RSP02028BZ.html" target="_blank">3RSP02028BZ</a></p>
</div>
</div>
</div>

### Power strip

Several smart sockets in one strip.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3sqLPWf" target="_blank"><img src="/buy/images_zigbee/powerstrip.avif" alt="Zigbee power strip with 4 outlets and 2 USB ports" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee power strip with 4 outlets and 2 USB ports</strong>
<p>4x outlets (max. 16A) and 2x USB-A (5V 2.1A), the two USB ports can also be controlled independently. Verions for EU/US/JP available, with overload protection switch, 1.5m extension cable, manual master switch and an LED indicator for each socket.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a href="https://s.click.aliexpress.com/e/_c3sqLPWf" target="_blank">AliExpress 1</a> | 
<a href="https://s.click.aliexpress.com/e/_c4WMorsL" target="_blank">AliExpress 2</a> | 
<a href="https://link.amazon/B0fqIww6O#ad" target="_blank">Amazon US</a> |
<a href="https://amzn.to/46nuiFT#ad" target="_blank">Amazon</a>
</p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/SM-0306E-2W.html" target="_blank">SM-0306E-2W</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3Owohyj" target="_blank"><img src="/buy/images_zigbee/powerstrip2.avif" alt="Zigbee power strip with 4 outlets and 2 USB ports - Lellki" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee power strip with 4 outlets and 2 USB ports - Lellki</strong>
<p>4x outlets (max. 16A 4000W) and 2x USB-A (5V 3A) fast charging, the two USB ports are controlled together. Suitable for EU, with a physical button and LED indicator for each socket, overload protection, 1.8m extension cable and a manual master switch.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3Owohyj" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/E220-KR4N0Z0-HA.html" target="_blank">E220-KR4N0Z0-HA (WP33)</a></p>
</div>
</div>
</div>

### Infrared remote control

Control infrared devices, like an AC or TV, from automations.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_DEUWZ73" target="_blank"><img src="/buy/images_zigbee/z2m/UFO-R11.jpg" alt="Zigbee IR remote control - Moes" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee IR remote control - Moes</strong>
<p>Learns the codes of your remote control and sends them via Zigbee2MQTT. Runs on batteries.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_DEUWZ73" target="_blank">AliExpress 1</a> | <a href="https://s.click.aliexpress.com/e/_c4qifs41" target="_blank">AliExpress 2</a> | <a href="https://amzn.to/4wzymgc#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/495yrxA#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/UFO-R11.html" target="_blank">UFO-R11</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3K9kvNX" target="_blank"><img src="/buy/images_bbt/wifi_ir_rf_433.avif" alt="WiFi IR remote control RM4 Mini - Broadlink" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">WiFi option</span><strong>WiFi IR remote control RM4 Mini - Broadlink</strong>
<p>Works over WiFi instead of Zigbee, so no Zigbee network needed.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3K9kvNX" target="_blank">AliExpress</a> | <a href="https://amzn.to/4tvsH8Z#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4lbgPoa#ad" target="_blank">Amazon</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3XeEb4V" target="_blank"><img src="/buy/images_bbt/wifi_ir_rf_433.avif" alt="WiFi IR remote control - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Cheaper WiFi option</span><strong>WiFi IR remote control - Tuya</strong>
<p>Also works over WiFi, for a lower price than the Broadlink.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3XeEb4V" target="_blank">AliExpress</a> | <a href="https://amzn.to/4h1HsLO#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4eJPxlw#ad" target="_blank">Amazon</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_DnbfWjP" target="_blank"><img src="/buy/images_bbt/wifi_ir_rf_433.avif" alt="WiFi IR + RF + 433 + 315 remote control - Moes" loading="lazy"></a>
<div class="hp-tile-body"><strong>WiFi IR + RF + 433 + 315 remote control - Moes</strong>
<p>Model: RF-R1 / UFO-R2-RF</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_DnbfWjP" target="_blank">AliExpress</a> | <a href="https://amzn.to/4lttIud#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/46GqsrC#ad" target="_blank">Amazon</a></p>
</div>
</div>
</div>

### Radiator thermostat

Heat only the rooms and moments that need it.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3jO77RD" target="_blank"><img src="/buy/images_zigbee/thermostat.avif" alt="Zigbee smart radiator thermostat - Moes / Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee smart radiator thermostat - Moes / Tuya</strong>
<p>With weekly schedule, open window detection, frost protection and child lock. Runs on 2x AA.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3jO77RD" target="_blank">AliExpress</a> | <a href="https://amzn.to/4hX8D9A#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TV02-Zigbee.html" target="_blank">TV02</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://amzn.to/4epec2w#ad" target="_blank"><img src="/buy/images_zigbee/z2m/WT-A03E.png" alt="Zigbee smart radiator thermostat W600 - Aqara" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee smart radiator thermostat W600 - Aqara</strong>
<p>With weekly schedule, open window detection and child lock.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://amzn.to/4epec2w#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/WT-A03E.html" target="_blank">Aqara WT-A03E</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c32EXGBI" target="_blank"><img src="/buy/images_zigbee/z2m/TRV-ZBT.png" alt="Zigbee smart radiator thermostat TRV Gen2 - Sonoff" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee smart radiator thermostat TRV Gen2 - Sonoff</strong>
<p>Compact, with a color display, weekly schedule, open window detection, frost protection and child lock.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c32EXGBI" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TRV-ZBT.html" target="_blank">TRV-ZBT</a></p>
</div>
</div>
</div>

### Smart curtains

Open and close your curtains automatically.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://www.robbshop.nl/pre-order-slide-slim-gordijnsysteem-wifi" target="_blank"><img src="/projects/images_slide_curtain/slide_module.webp" alt="Slide Pro smart curtain motor" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">WiFi</span><strong>Slide Pro</strong>
<p>Works fully local over WiFi, on your existing U-rail. Not an affiliate link, I'm just a happy user.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://www.robbshop.nl/pre-order-slide-slim-gordijnsysteem-wifi" target="_blank">Robbshop</a></p>
</div>
</div>
</div>

### Plant soil sensor

Know when your plants need water.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3cc9P3h" target="_blank"><img src="/buy/images_zigbee/TS0601_soil_3.png" alt="Zigbee soil humidity sensor - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee soil humidity sensor - Tuya</strong>
<p>Measures soil moisture and temperature, for indoor and outdoor. Runs on 2x AAA.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3cc9P3h" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TS0601_soil_3.html" target="_blank">TS0601_soil_3</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3tIjR3z" target="_blank"><img src="/buy/images_zigbee/soil_sensor_tuya_alt.png" alt="Alternative: Zigbee soil humidity sensor - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Alternative: Zigbee soil humidity sensor - Tuya</strong>
<p>A different model to measure the soil moisture. Make sure you select the Zigbee version.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3tIjR3z" target="_blank">AliExpress</a></p>
</div>
</div>
</div>

---

## Outdoor sensors

There are also outdoor sensors and actuators available, like water-resistant sockets, lights and even a weather station. Find here a set of preselected devices for your garden or garden room.

### Waterproof contact sensor

Detect a gate, shed door or mailbox, also in the rain.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c2QboG2R" target="_blank"><img src="/buy/images_outdoor/zigbee_contact_sensor_waterproof.png" alt="Zigbee Waterproof IP65 Contact sensor 2xAAA powered - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee Waterproof IP65 Contact sensor 2xAAA powered - Tuya</strong>
<p>I use this one on my <a href="/garden-gate-waterproof-contact-sensor">garden gate</a>.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c2QboG2R" target="_blank">AliExpress</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_bMciWAao" target="_blank"><img src="/buy/images_outdoor/zigbee_contact_sensor_waterproof_2.jpg" alt="Zigbee Waterproof IP65 Contact sensor 2xAAA powered - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Alternative Zigbee Waterproof IP65 Contact sensor 2xAAA powered - Tuya</strong>
<p>Same function in a different, sleek white housing.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_bMciWAao" target="_blank">AliExpress</a></p>
</div>
</div>
</div>

### Waterproof temperature sensor

Measure the outdoor temperature and humidity.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3nLEH8P" target="_blank"><img src="/buy/images_outdoor/zigbee_temperature_humidity_sensor_waterproof.png" alt="Zigbee waterproof temperature and humidity sensor" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee waterproof temperature and humidity sensor</strong>
<p>Useful to protect plants and pumps against frost, or to control an outdoor heater.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt="">
<a href="https://s.click.aliexpress.com/e/_c3nLEH8P" target="_blank">AliExpress</a> | 
<a href="https://link.amazon/B05vCSYgk#ads" target="_blank">Amazon</a>
</p>
</div>
</div>
</div>

### Weather stations

Full-blown weather stations with Home Assistant integration.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile hp-tile-stretch">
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
<a href="https://s.click.aliexpress.com/e/_oBO5vtN" target="_blank"><img src="/buy/images_weather/ecowitt_display.avif" alt="Ecowitt HP2564 Wittboy Weather Station" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Radio</span><strong>Ecowitt HP2564 Wittboy</strong>
<p>With HP2560 7" display, which is also the gateway.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://s.click.aliexpress.com/e/_oBO5vtN" target="_blank">AliExpress</a></p>
</div>
</div>
</div>

### Outdoor lights

Floodlights and LED strips for your garden.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c33cMABX" target="_blank"><img src="/buy/images_zigbee/z2m/GL-FL-001P.jpg" alt="Zigbee Floodlight - Gledopto" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee Floodlight - Gledopto</strong>
<p>10 W, 12 V DC floodlight to light up a larger area.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c33cMABX" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/GL-FL-001P.html" target="_blank">GL-FL-001P</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_ookcWte" target="_blank"><img src="/buy/images_zigbee/z2m/TS0503B.jpg" alt="Zigbee RGB 5m LED strip" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee RGB 5m LED strip</strong>
<p>Choose the waterproof IP65 version. Available in 5 or 10 meters, with white or warm white.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_ookcWte" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TS0503B.html" target="_blank">TS0503B</a></p>
</div>
</div>
</div>

### Soil sensor

Know if your garden plants have enough water.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3cc9P3h" target="_blank"><img src="/buy/images_zigbee/z2m/TS0601_soil_3.png" alt="Zigbee soil humidity sensor - Tuya" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee soil humidity sensor - Tuya</strong>
<p>Measures soil moisture and temperature. Runs on two AAA batteries. Make sure you select the Zigbee version.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3cc9P3h" target="_blank">AliExpress</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/TS0601_soil_3.html" target="_blank">TS0601_soil_3</a></p>
</div>
</div>
</div>

### Outdoor socket

Water-resistant smart sockets for everything you plug in outside.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://link.amazon/B09IdszIT" target="_blank"><img src="/buy/images_zigbee/osram_outdoor_plug.jpg" alt="Zigbee outdoor power socket SMART+ Compact Outdoor - OSRAM" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee outdoor power socket SMART+ Compact Outdoor - OSRAM</strong>
<p>Compact plug, can handle 3680 W and 16 A, has an IP44 rating, power measurement and an on/off button.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://link.amazon/B09IdszIT" target="_blank">Amazon</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://amzn.to/4gBFjop#ad" target="_blank"><img src="/buy/images_zigbee/ledvance_outdoor_plug.jpg" alt="Zigbee outdoor power socket - LEDVANCE" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee outdoor power socket - LEDVANCE</strong>
<p>Can handle 3680 W, has an IP44 rating and power measurement.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://amzn.to/4gBFjop#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/4099854293276.html" target="_blank">4099854293276</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://amzn.to/40SVJoc#ad" target="_blank"><img src="/buy/images_zigbee/z2m/A4Z.jpg" alt="Zigbee dual port power socket with power measurement - Nous" loading="lazy"></a>
<div class="hp-tile-body"><strong>Zigbee dual port power socket with power measurement - Nous</strong>
<p>A dual socket outdoor device, where each socket can be controlled individually, with power consumption measurements.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://amzn.to/40SVJoc#ad" target="_blank">Amazon</a></p>
<p class="hp-store-links"><img src="/zigbee/images/zigbee2mqtt.png" alt="Zigbee2MQTT"><a href="https://www.zigbee2mqtt.io/devices/A4Z.html" target="_blank">A4Z</a></p>
</div>
</div>
</div>

<p class="hp-flow-arrow">&darr;</p>

---

## 4. Power and accessories

Most Zigbee devices run on batteries for years, but sometimes you need other ways to power them, or just the right cable.

### Batteries

Common battery types and battery eliminators.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3TYc1KB" target="_blank"><img src="/buy/images_diy/battery_eliminator.png" alt="AA battery replacement with USB" loading="lazy"></a>
<div class="hp-tile-body"><strong>AA battery replacement with USB</strong>
<p>For devices on AA batteries. Powered via USB, so you can connect several to one USB hub.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3TYc1KB" target="_blank">AliExpress</a> | <a href="https://amzn.to/4lv9H7M#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/44KY45l#ad" target="_blank">Amazon</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4dxAuXd" target="_blank"><img src="/buy/images_diy/battery_eliminator.png" alt="AAA battery replacement with USB" loading="lazy"></a>
<div class="hp-tile-body"><strong>AAA battery replacement with USB</strong>
<p>The same USB solution, for devices on the smaller AAA batteries.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c4dxAuXd" target="_blank">AliExpress</a> | <a href="https://amzn.to/4cqCQwo#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/4jnFDZB#ad" target="_blank">Amazon</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_opan0OF" target="_blank"><img src="/buy/images_diy/battery_eliminator.png" alt="AAA battery replacement with power socket EU" loading="lazy"></a>
<div class="hp-tile-body"><strong>AAA battery replacement with power socket EU</strong>
<p>For AAA devices, with an EU plug directly into the wall outlet. No USB adapter needed.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_opan0OF" target="_blank">AliExpress</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_DDUCKpH" target="_blank"><img src="/buy/images_batteries/cr2032_to_usb.webp" alt="CR2032 battery replacement with USB" loading="lazy"></a>
<div class="hp-tile-body"><strong>CR2032 battery replacement with USB</strong>
<p>For small devices and sensors on a CR2032 coin cell.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_DDUCKpH" target="_blank">AliExpress</a> | <a href="https://amzn.to/3YWg1LO#ad" target="_blank">Amazon US</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3nZhTbN" target="_blank"><img src="../projects/images_christmas_decorations/USB_to_clip_3v.avif" alt="USB A or C to clips 3V (same voltage as two batteries)" loading="lazy"></a>
<div class="hp-tile-body"><strong>USB A or C to clips 3V (same voltage as two batteries)</strong>
<p>Clips instead of a dummy battery, for devices that run on 3 V.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3nZhTbN" target="_blank">AliExpress</a></p>
</div>
</div>
</div>

### Cables

USB cables and extension cables for your ESP and Zigbee stick.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c32Nxdc7" target="_blank"><img src="../esphome/images/micro_usb_cable.jpg" alt="Micro USB cable" loading="lazy"></a>
<div class="hp-tile-body"><strong>Micro USB cable</strong>
<p>To power ESP boards with a micro USB port.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c32Nxdc7" target="_blank">AliExpress</a> | <a href="https://amzn.to/42C3sHw#ad" target="_blank">Amazon US</a> | <a href="https://amzn.to/3CAUNdU#ad" target="_blank">Amazon</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4egHUiz" target="_blank"><img src="/buy/images_zigbee/usb_c_cable.jpg" alt="USB-A to USB-C cable" loading="lazy"></a>
<div class="hp-tile-body"><strong>USB-A to USB-C cable</strong>
<p>To power ESP boards with a USB-C port from a normal USB-A adapter.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c4egHUiz" target="_blank">AliExpress</a> | <a href="https://amzn.to/3RdjocW#ad" target="_blank">Amazon US</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_EvdirFL" target="_blank"><img src="/buy/images_diy/usb_c_cable.avif" alt="USB-C to USB-C power cable" loading="lazy"></a>
<div class="hp-tile-body"><strong>USB-C to USB-C power cable</strong>
<p>With 90-degree connectors, useful in tight spaces.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_EvdirFL" target="_blank">AliExpress</a> | <a href="https://amzn.to/3RaTlDi#ad" target="_blank">Amazon US</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_oFCMjGU" target="_blank"><img src="/buy/images_zigbee/usb_a_extension_cable.webp" alt="USB A Extension Cable Male to Female" loading="lazy"></a>
<div class="hp-tile-body"><strong>USB A Extension Cable Male to Female</strong>
<p>To move your Zigbee dongle away from your server. See the <a href="smart_home_best_buy_tips#zigbee-coordinator">Zigbee coordinator</a> chapter.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_oFCMjGU" target="_blank">AliExpress</a> | <a href="https://amzn.to/42tTmaE#ad" target="_blank">Amazon US</a></p>
</div>
</div>
</div>

### Power adapters

5V USB power adapters for your devices.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3r0c6Ot" target="_blank"><img src="/esphome/images/5v_power_adapter.jpg" alt="5V 2A EU USB power adapter" loading="lazy"></a>
<div class="hp-tile-body"><strong>5V 2A EU USB power adapter</strong>
<p>To power your USB devices.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3r0c6Ot" target="_blank">AliExpress</a> | <a href="https://s.click.aliexpress.com/e/_c4O9TuSp" target="_blank">AliExpress 2</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3hipKZb" target="_blank"><img src="/buy/images_diy/usb_power_charger.png" alt="5V USB EU power adapter" loading="lazy"></a>
<div class="hp-tile-body"><strong>5V USB EU power adapter</strong>
<p>To power multiple USB devices, with fast charging and 3.1A.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3hipKZb" target="_blank">AliExpress</a> | <a href="https://amzn.to/4cvtLCK#ad" target="_blank">Amazon US</a></p>
</div>
</div>
</div>

### Battery powered with PIR

Not connected, but still smart with a built-in PIR sensor.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c3600dTj" target="_blank"><img src="/buy/images_diy/battery_powered_pir_lights.avif" alt="Battery powered PIR lights" loading="lazy"></a>
<div class="hp-tile-body"><strong>Battery powered PIR lights</strong>
<p>Turn on automatically when you walk by. Useful for closets or stairs without power.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c3600dTj" target="_blank">AliExpress</a> | <a href="https://amzn.to/42zFj4t#ad" target="_blank">Amazon US</a></p>
</div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_c4c4gh1d" target="_blank"><img src="/buy/images_kitchen/soap_dispenser2.avif" alt="Battery powered automatic soap dispenser" loading="lazy"></a>
<div class="hp-tile-body"><strong>Battery powered automatic soap dispenser</strong>
<p>Dispenses foam soap without touching it, in four levels. Select the foam version, not the liquid one.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c4c4gh1d" target="_blank">AliExpress</a> | <a href="https://amzn.to/46IqsFS#ad" target="_blank">Amazon US</a></p>
</div>
</div>
</div>

---

## ESPHome DIY sensors

<div class="hp-tiles hp-options">
<a class="hp-card hp-tile" href="esphome_diy">
<img src="/esphome/images/esp32.webp" alt="ESPHome DIY sensors - Best Buy Tips" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Best Buy Tips</span><strong>ESPHome DIY sensors</strong><p>Hardware tips to create your own sensors with ESPHome for Home Assistant.</p></div>
</a>
</div>

---

## Related articles

<div class="hp-tiles hp-options">
<a class="hp-card hp-tile" href="/ideas/home_automation_ideas">
<img src="/ideas/images/idea.png" alt="Home Automation Ideas" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Ideas</span><strong>Home Automation Ideas</strong><p>For integration ideas, get inspired to make your home smart.</p></div>
</a>
<a class="hp-card hp-tile" href="/projects/smart_mailbox">
<img src="/projects/images_mailbox/traditional_mailbox.png" alt="Smart traditional mailbox" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Project</span><strong>Smart traditional mailbox</strong><p>Make your traditional mailbox smart with a contact sensor and Home Assistant.</p></div>
</a>
<a class="hp-card hp-tile" href="/projects">
<img src="/projects/images_allux-600/sticker_package_box.jpg" alt="Projects" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Projects</span><strong>All my projects</strong><p>Bigger home automation projects I've built, with the hardware I used in each.</p></div>
</a>
</div>
