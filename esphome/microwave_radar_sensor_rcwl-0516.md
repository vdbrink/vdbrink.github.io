---
title: ESPHome presence detection with the RCWL-0516 microwave radar sensor
description: "Create your own ESPHome motion and presence sensor based on the RCWL-0516 sensor for Home Assistant"
category: ESPHome
tags: [ESP, ESPHome, hardware, DIY, sensor, Home Assistant, motion sensor, presence detection]
image: /esphome/images_rcwl-0516/rcwl_0516_wired.jpg
permalink: /esphome/microwave_radar_sensor_rcwl-0516
last_modified_at: 2026-11-11
---
{% capture imgBasket %}<img src="../buy/images/basket.png" alt="" style="margin-right:5px;margin-top:4px;padding-right:2px;float:left"/>{% endcapture %}

# ESPHome Presence detection with a microwave radar sensor

*Based on the RCWL-0516 sensor*

## Introduction

<img alt="RCWL-0516 microwave radar sensor" src="images_rcwl-0516/rcwl_0516_microwave_radar_sensor.jpg" height="150px" style="margin-left:15px;float:right"/>

The RCWL-0516 microwave sensor is a cheap motion and presence detection sensor based on radar technology.\
The advantage above a traditional PIR motion sensor is that you can hide it out of sight by placing it, for example, inside a closet.\
The advantage is also that this sensor is a cheap one (~&euro;0,45/p)

No extra hub needed, the protocol is over WiFi.

## My solution

I used this sensor in combination with a compact D1 mini ESP chip to create multiple, low-priced, motion and occupancy detection sensors which also works in Home Assistant.

<a href="images_rcwl-0516/rcwl_0516_wired.jpg">
<img src="images_rcwl-0516/rcwl_0516_wired.jpg" alt="hardware connected" width="400px"/>
</a>

<a href="images_rcwl-0516/rcwl_0516_closed_box.jpg">
<img src="images_rcwl-0516/rcwl_0516_closed_box.jpg" alt="final closed box" width="400px"/>
</a>

Click on the photos to see them in fullscreen.

---

## Table of Contents
<!-- TOC -->
* [My solution](#my-solution)
* [Required hardware](#required-hardware)
* [Connect the hardware](#connect-the-hardware)
* [Required software](#required-software)
* [Test if it works](#test-if-it-works)
* [Home Assistant](#home-assistant)
<!-- TOC -->

---

## Required hardware

These hardware components do I use for this project:
The sensor, an ESP, wires, usb cable and a power adapter.

No extra hub needed, the protocol is over WiFi.

> Also affiliate links are used here. Same price as normal, but now you also sponsor this blog with a few cents.

### RCWL-0516 microwave sensor

This radar sensor detects human motion and presence via doppler radar signals.\
The range of this sensor is 2-5 meters.\
The signal goes through wood and even a brick wall of 10 cm.\
You can block a part of the detection signal by using aluminum foil in the case.\
You can also use it in a bathroom to detect a person behind a glass door or stone wall with the sensor placed in a nearby closet.

[Detailed information about this sensor.](https://github.com/jdesbonnet/RCWL-0516?tab=readme-ov-file#rcwl-0516-information)

Click to zoom:

<a href="images_rcwl-0516/multiple_top.jpg">
<img src="images_rcwl-0516/multiple_top.jpg" height="150px" alt="multiple RCWL-0516 presence sensor top" /></a>
<a href="images_rcwl-0516/multiple_bottom.jpg">
<img src="images_rcwl-0516/multiple_bottom.jpg" height="150px" alt="multiple RCWL-0516 presence sensor bottom" />
</a>

You can buy a single sensor for around &euro; 0,45 or buy 5 or 10 in bulk,
which is cheaper per piece if you plan to create multiple sensors to use around the house.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_Dc8YZ39" target="_blank"><img src="/esphome/images_rcwl-0516/rcwl_0516_microwave_radar_sensor.jpg" alt="RCWL-0516 microwave sensor" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Sensor</span><strong>RCWL-0516 microwave sensor</strong>
<p>Buy a single piece, or in bulk if you plan to create multiple sensors.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_Dc8YZ39" target="_blank">Single piece</a> | <a href="https://s.click.aliexpress.com/e/_Dee7OwP" target="_blank">Per 10 pieces</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://s.click.aliexpress.com/e/_ooKDQkk" target="_blank"><img src="/esphome/images/esp_d1_mini.jpg" alt="ESP8266 D1 mini" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">ESP board</span><strong>ESP8266 D1 mini</strong>
<p>You can use any ESP board, but on this page I use the tiny ESP8266 D1 mini. The pins are not soldered on the board yet (with some practice even you can do it for sure!). Choose the "D1 mini".</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://s.click.aliexpress.com/e/_ooKDQkk" target="_blank">AliExpress</a></p></div>
</div>
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_DEy2mvt" target="_blank"><img src="/esphome/images/dupont_cable_mix.webp" alt="Dupont cables" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Wires</span><strong>Dupont cables</strong>
<p>To connect the ESP pins with the sensor pins. I used female-to-female because I soldered the pin heads on the ESP and sensor. Better order all three types at once, also for any further projects.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_DEy2mvt" target="_blank">AliExpress 1</a> | <a href="https://s.click.aliexpress.com/e/_EIjrYwZ" target="_blank">AliExpress 2</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://s.click.aliexpress.com/e/_DDALbXD" target="_blank"><img src="/esphome/images/diy_cases.png" alt="Plastic DIY case" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Case</span><strong>Plastic DIY case</strong>
<p>Any case with a minimum length of 7 cm, width of 3 cm and height of 3 cm can be used. A plastic box from a local shop or a small decorative statuette works too.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://s.click.aliexpress.com/e/_DDALbXD" target="_blank">AliExpress</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://s.click.aliexpress.com/e/_c32Nxdc7" target="_blank"><img src="/esphome/images/micro_usb_cable.jpg" alt="Micro USB to USB-A cable" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Power</span><strong>Micro USB to USB-A cable</strong>
<p>A cable to power the ESP.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://s.click.aliexpress.com/e/_c32Nxdc7" target="_blank">AliExpress</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<a href="https://s.click.aliexpress.com/e/_c3r0c6Ot" target="_blank"><img src="/esphome/images/5v_power_adapter.jpg" alt="5V USB EU power adapter" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Power</span><strong>5V USB EU power adapter</strong>
<p>A power adapter to power the ESP and sensor.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://s.click.aliexpress.com/e/_c3r0c6Ot" target="_blank">AliExpress</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<a href="/buy/esphome_diy#tools" target="_blank"><img src="/buy/images_diy/soldering_kit_clean.webp" alt="Soldering tools" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Soldering</span><strong>Soldering tools</strong>
<p>This project requires some soldering. If you don't have a soldering iron and tin wire yet, check the buy tips.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="/buy/esphome_diy#tools" target="_blank">Buy tips</a></p></div>
</div>
</div>

Found a dead link? [Please inform me](https://github.com/vdbrink/vdbrink.github.io/issues) or look at [ESPHome DIY sensors - Best Buy Tips](../buy/esphome_diy) for alternative links.

---
## Connect the hardware

This table shows how the ESP D1 mini is connected with the RCWL-0516.

| Connected pins                                                                                                                                                      | ESP8266 Wemos <br>D1 mini pins                                                                                                                       | RCWL-0516 pins                                                                                                                            |
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="images_rcwl-0516/d1_mini_pins_connected.jpg"><img src="images_rcwl-0516/d1_mini_pins_connected.jpg" height="250px" alt="Connect ESPHome RCWL-0516" /></a>  | <a href="images/pins_esp8266_wemos_d1_mini.png"><img src="images/pins_esp8266_wemos_d1_mini.png" alt="Pins on a ESP8266 d1 mini" height="250"/></a>  | <a href="images_rcwl-0516/rcwl_0516_pins.jpg"><img src="images_rcwl-0516/rcwl_0516_pins.jpg" alt="Pins on a RCWL-0516" height="150"/></a> |

Click on the photos/image to open it fullscreen.

| ESP D1 pin | GPIO pin | RCWL-0516 pin | cable color | description                                 |
|------------|----------|---------------|-------------|---------------------------------------------|
| D2         | GPIO4    | VOUT          | blue        | RCWL sends HIGH signal when motion detected |
| GND        | GND      | GND           | green       | ground                                      |
| 5V         | 5V       | VIN           | yellow      | power                                       |

&ast; The `GPIO pin` is the port which is used in the ESPHome yaml.

I've made a small hole in the case for the power USB cable.\
The sensor has a front, which is the side with the circle, this is the antenna, and detects in that direction.\
It detects through the case, so no extra holes are needed in the case.

<a href="images_rcwl-0516/rcwl_0516_in_the_box.jpg">
<img src="images_rcwl-0516/rcwl_0516_in_the_box.jpg" height="250px" alt="RCWL-0516 in a box" />
</a>

<a href="images_rcwl-0516/rcwl_0516_closed_box.jpg">
<img src="images_rcwl-0516/rcwl_0516_closed_box.jpg" height="250px" alt="RCWL-0516 in a closed box" />
</a>

---

## Required software

### ESPHome

![ESPHome](images/esphome.png)

The only software you need is <a href="https://esphome.io/" target="_blank">ESPHome</a>.

This software is used to flash the config file to the ESP board.

Their website contains a lot of information about how-to config all kinds of sensors.
Also, the one we used here, a binary sensor:

* [ESPHome Binary Sensor Component page](https://esphome.io/components/binary_sensor/)

#### Flash the script

There are a lot of ways to flash the config file with ESPHome to the board.\
Read [how to flash ESPHome](esphome_flashing) to upload it.

Connect the ESP via USB to the computer.

One possible way is to run python in command line:

```bash
> esphome "microwave sensor RCWL-0516.yaml" run
```

The "microwave sensor RCWL-0516.yaml" YAML file
```yaml
# Source code by vdbrink.github.io
# ESPHome configuration ESP and radar occupancy sensor
esphome:
  name: esp_microwave_1
  comment: Occupancy sensor
  platform: ESP8266
  board: d1_mini

wifi:
  ssid: "XXX"
  password: "XXX"
  fast_connect: true # only needed for hidden SSID

# Push the data also to MQTT topics: 
# * esp_microwave_1/binary_sensor/microwave_sensor_1/state
mqtt:
  broker: 192.168.XXX.XXX
  port: 1883
  username: "XXXX"
  password: "XXXX"

# Enable logging to the console
logger:

# Home Assistant integration
api:

# Sensors definitions
# See https://esphome.io/components/binary_sensor/ for all config parameters
binary_sensor:
  - platform: gpio
    pin: D2
    name: "Microwave Sensor 1"
    id: microwave_sensor_1
    device_class: motion
    filters:
      - delayed_off: 10s # wait for 10 seconds without motion to send OFF. 
      # Play with this value, to find the right balance. For bed/bathroom or office it can be much higher compare to a walk through hallway. 
```

---
## Test if it works

Now the data is flashed, check if the sensor pushes the data correctly.

### Via console
If you flash the ESP via the console and enabled logging,
you see the readings in the console direct after the ESP is flashed.

### Via Home Assistant

Once the ESP is online it automatically registers itself by Home Assistant if you installed ESPHome.

You will see a new device with one entity.

<img src="images_rcwl-0516/rcwl-0516_esphome_sensor.png" alt="New ESPHome sensor in Home Assistant" width="400px">

### Via MQTT
One way is to test, if the ESP works now, check for incoming MQTT messages (if you enabled it in the config).  
On Windows you can use the application MQTT Explorer.
The sensor sends it data to the topics `/esp_microwave_1/binary_sensor/microwave_sensor_1/state`

<img src="images_rcwl-0516/rcwl-0516_mqtt_explorer.png" alt="MQTT data" width="400px">

---

## Home Assistant

In Home Assistant, you now have a new boolean sensor if presence is detected.

<img src="images_rcwl-0516/rcwl-0516_ha_detected.png" alt="Home Assistant sensor" width="400px">

[Buy here the required hardware >](#required-hardware)

Good luck with creating it!