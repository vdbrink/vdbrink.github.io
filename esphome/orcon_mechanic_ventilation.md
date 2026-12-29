---
title: Control an Orcon mechanic ventilation system from Home Assistant
description: "Control an Orcon mechanical ventilation unit from Home Assistant with ESPHome, step by step."
date: 2022-06-24
category: ESPHome
tags: [Orcon, ESP, ESPHome, hardware, DIY, ventilation, Home Assistant, sensor, CO2]
image: /esphome/orcon_images/wires_connected.jpg
permalink: /esphome/orcon_mechanic_ventilation
last_modified_at: 2026-12-29
---
{% capture imgBasket %}<img src="/buy/images/basket.png" alt="" style="margin-right:5px;margin-top:4px;padding-right:2px;float:left"/>{% endcapture %}

# Control an Orcon mechanic ventilation system from Home Assistant

*Based on an original Orcon remote*

## Introduction

For a few years this project was on top of my automation wishlist. I tried different approaches to get this done, and now it works like a charm, I want to share my solution and the knowledge I gathered over the years.  

I know there are many more people like me struggling to get this automated.

On this page, you can read all about how you can set it up yourself.

<details markdown="1">
  <summary><b>> Click here to see all compatible Orcon systems >></b></summary>

Because the Orcon remote 15RF is compatible with a lot of Orcon ventilation models, this solution will work if you have one of these models: 
 Compact-10RHB, MPV-10WRB, MVS-15R, MVS-15RH, MVS-15RHB, MVS-5RHBP, HRC-300/400-15BRH, HRC-300/400BRPH-15, HRC-220/225-15BR, HRC-300/400/500, HRC-425/570, HRC-350/450.
</details>

## My solution

With my solution, I use an extra original remote connected and controlled by an ESP8266.

![Orcon MVS 15 controlled by ESP](orcon_images/orcon_compact_10rhb_esp_controlled.jpg "Orcon MVS 15 controlled by ESP")

Now I can control it from my Home Assistant dashboard.  
I created three different designs to control it to see which one I like the most. You can find all code on this page.

<a href="#home-assistant-dashboard-remotes"><img src="orcon_images/home_assistant_orcon_remote_all_types.jpg" alt="Home Assistant dashboard" title="Home Assistant dashboard" width="411px"></a>

I can also automatically trigger it, via MQTT, from Node-RED based on different sensors around the house.

---

## Table of Contents
<!-- TOC -->
* [Schematic presentation](#schematic-presentation)
* [Required hardware](#required-hardware)
* [Connect the hardware](#connect-the-hardware)
* [ESPHome](#esphome)
* [Register the remote to the ventilation system](#register-the-remote-to-the-ventilation-system)
* [Test if it works](#test-if-it-works)
* [Read the current mode](#read-the-current-mode)
* [Home Assistant dashboard remotes](#home-assistant-dashboard-remotes)
* [Triggers](#triggers)
* [Possible improvements](#possible-improvements)
* [Other approaches to control it](#other-approaches-to-control-it)
* [References](#references)
* [Credits](#credits)
* [Related articles](#related-articles)
<!-- TOC -->

---

## Schematic presentation

A schematic presentation of how my solution works and which protocols are used.

![Flow diagram](orcon_images/flow_diagram.jpg)

---

## Required hardware

These are the hardware components I use for this project:

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile hp-tile-stretch">
<img src="/esphome/orcon_images/orcon_15rf_remote.jpg" alt="Original Orcon 15RF remote control" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Remote</span><strong>Original Orcon 15RF remote control</strong>
<p>The original RF remote that is connected to the ESP. Optional, because you can also use your orginal remote for it.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a class="hp-stretch-link" href="https://www.ventilatieshop.com/orcon-afstandbediening-rf-voor-mvs-woonhuisventilatoren/" target="_blank">Ventilatieshop</a></p></div>
</div>
<div class="hp-card hp-tile">
<img src="/esphome/images/esp8266_nodemcu.jpg" alt="ESP8266 NodeMCU v3" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Controller</span><strong>ESP8266 NodeMCU v3</strong>
<p>Or a comparable ESP board.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c30mVk0B" target="_blank">AliExpress 1</a> | <a href="https://s.click.aliexpress.com/e/_c3YHyskJ" target="_blank">AliExpress 2</a></p></div>
</div>
<div class="hp-card hp-tile">
<img src="/esphome/images/dupont_female_to_female.jpg" alt="Dupont female to female wires" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Wires</span><strong>Dupont female to female wires</strong>
<p>To connect the adapter to the ESP.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_mtwCZyA" target="_blank">AliExpress 1</a> | <a href="https://s.click.aliexpress.com/e/_EIjrYwZ" target="_blank">AliExpress 2</a></p></div>
</div>
<div class="hp-card hp-tile">
<img src="/esphome/orcon_images/adapter_8pins_1mm.jpg" alt="Adapter 8 pins, 1 mm pitch" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Adapter</span><strong>Adapter 8 pins, 1 mm pitch</strong>
<p>Make sure you select the correct product: 8P, 1 mm pitch (NOT the 0.5 mm), with pin head.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_c2zKW7Sn" target="_blank">AliExpress 1</a> | <a href="https://s.click.aliexpress.com/e/_c4bdMgV1" target="_blank">AliExpress 2</a> | <a href="https://s.click.aliexpress.com/e/_c3yKO21h" target="_blank">AliExpress 3</a></p></div>
</div>
<div class="hp-card hp-tile">
<img src="/esphome/orcon_images/flat_cable_8pins_1mm.jpg" alt="Flat cable 8 pins, 1 mm pitch" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Cable</span><strong>Flat cable 8 pins, 1 mm pitch</strong>
<p>Also 1 mm pitch (NOT the 0.5 mm). The length and if the connectors are on the same side is up to you.</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_DEsQVNl" target="_blank">AliExpress 1</a> | <a href="https://s.click.aliexpress.com/e/_c30XX6Kb" target="_blank">AliExpress 2</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<img src="/esphome/images/micro_usb_cable.jpg" alt="Micro USB cable" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Power</span><strong>Micro USB cable</strong>
<p>To power the ESP.</p>
<p class="hp-store-links"><a class="hp-stretch-link" href="../buy/esphome_diy#micro-usb-power-cable" target="_blank">Buy link</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<img src="/esphome/images/5v_power_adapter.jpg" alt="5V USB EU power adapter" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Power</span><strong>5V USB EU power adapter</strong>
<p>To power the ESP.</p>
<p class="hp-store-links"><a class="hp-stretch-link" href="../buy/esphome_diy#v-usb-adapter" target="_blank">Buy link</a></p></div>
</div>
<div class="hp-card hp-tile hp-tile-stretch">
<img src="/esphome/orcon_images/blitzwolf_shp-15_zigbee_socket.jpg" alt="Smart power socket with power measurement" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Optional</span><strong>Smart power socket with power measurement</strong>
<p>I use the Zigbee EU BlitzWolf SHP.</p>
<p class="hp-store-links"><a class="hp-stretch-link" href="../buy/zigbee_smart_socket" target="_blank">Buy link</a></p></div>
</div>
</div>

Affiliate links are used here.

Found a dead link? [Please inform me](https://github.com/vdbrink/vdbrink.github.io/issues) 


See [ESPHome DIY sensors Best Buy links](/buy/esphome_diy) for more DIY hardware Buy links.\
See [Zigbee Best Buy links](/buy/smart_home_best_buy_tips) for more Zigbee sensors Buy links.

---

## Connect the hardware

I've made close-up photos and a table showing how everything is connected.

### Connect the 15RF remote to the ESP

>  Click on the image to see the full photos of the connected wires.

| Connected pins close up                                                                                           | All connected cables                                                                                                         | Pins on an ESP8266 NodeMCU v3                                                                                                                |
|:------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------|
| <a href="orcon_images/esp_wires.jpg"><img src="orcon_images/esp_wires.jpg" alt="Connected pins close up" height="300px" /></a>  | <a href="orcon_images/wires_connected.jpg"><img src="orcon_images/wires_connected.jpg" alt="All connected cables" height="300px"/></a>  | <a href="images/pins_esp8266_mcu_v3.jpg"><img src="images/pins_esp8266_mcu_v3.jpg" alt="Pins on an ESP8266 NodeMCU v3" height="300px"/></a>  |

This table shows how the Orcon remote is connected, via the flat cable to the adapter, via the Dupont cables to the ESP.

> UPDATE: I heard from implementers that the adapter pin numbering can also be in reverse order or ground is on another pin (2 vs 3).
Please let me know which one is correct for you via [this issue](https://github.com/vdbrink/vdbrink.github.io/issues/2).

| Flat cable +<br>adapter pin | 15RF remote button | Dupont cable color | ESP pin |
|-----------------------------|--------------------|--------------------|---------|
| 1                           | -                  | -                  | -       |
| 2                           | ground             | purple             | G       |
| 3                           | timer*             |                    | -       |
| 4                           | automatic          | blue               | D1      |
| 5                           | away*              | -                  | -       |
| 6                           | mode 3             | green              | D6      |
| 7                           | mode 2             | yellow             | D5      |
| 8                           | mode 1             | orange             | D2      |

> *I haven't connected the 'timer' and 'away' buttons because I don't use them.

You can also replace the 3V CR2032 battery from the remote and connect the remote to the ESP, which can also provide the required 3V.

### Connect the smart socket

Place the smart power socket between the Orcon and the power wall plug.\
Based on the used power I can determine the current state.

---

## ESPHome
![ESPHome](images/esphome.png)

### Functionality
With ESPHome you can flash the ESP8266 with software to trigger the connected remote buttons by using the momentary switch functionality. This puts, for a few moments, a signal on a pin. This simulates a press on the button.
Because the ESP8266 has WiFi access, you can control this from any device in the network.

### Why ESPHome
ESPHome has seamless integration with Home Assistant and supports MQTT out of the box. This is all I need.
In the code, there are also these two ways defined to control the ESP. One via the `api` and the other one via `mqtt`. Via `api` all switches will automatically be discovered by Home Assistant. Via `mqtt` you can control it also from other applications like Node-RED.

### Flash the ESP

Connect the ESP via USB to the computer.  

Install ESPHome and compile the configuration code after you have configured your own WiFi, and configure (or remove) the MQTT section.

For more information about installing and flashing your ESP with ESPHome see the [ESPHome website](https://esphome.io/guides/getting_started_command_line.html) or [Peyanski ESPHome Installation Guide](https://peyanski.com/complete-esphome-installation-guide/#How_to_properly_connect_an_ESP_device_for_ESPHome_install).

<details markdown="1">
  <summary><b>> Click here to see the ESPHome configuration file >></b></summary>

```yaml
# Source code by vdbrink.github.io
# ESPHome configuration for the Orcon ventilation controller
esphome:
  name: orcon-mcu

esp8266:
  board: nodemcuv2

wifi:
  ssid: "xxx"
  password: "xxx"
  fast_connect: true # Add when your SSID is hidden

# Enable logging
logger:

# Update the ESP over WiFi
ota:
  - platform: esphome

# Home Assistant integration
api:

sensor:
  - platform: wifi_signal
    name: "Orcon ESP Signal Strength"
    update_interval: 300s
    
switch:
  - platform: gpio
    pin: D1
    inverted: True
    id: buttonA
  - platform: gpio
    pin: D2
    inverted: True
    id: button1
  - platform: gpio
    pin: D5
    inverted: True
    id: button2
  - platform: gpio
    pin: D6
    inverted: True
    id: button3
  - platform: template
    name: "Mode automatic"
    icon: "mdi:autorenew"
    turn_on_action:
    - switch.turn_on: buttonA
    - delay: 500ms
    - switch.turn_off: buttonA
  - platform: template
    name: "Mode 1"
    icon: "mdi:numeric-1-circle-outline"
    turn_on_action:
    - switch.turn_on: button1
    - delay: 500ms
    - switch.turn_off: button1
  - platform: template
    name: "Mode 2"
    icon: "mdi:numeric-2-circle-outline"
    turn_on_action:
    - switch.turn_on: button2
    - delay: 500ms
    - switch.turn_off: button2
  - platform: template
    name: "Mode 3"
    icon: "mdi:numeric-3-circle-outline"
    turn_on_action:
    - switch.turn_on: button3
    - delay: 500ms
    - switch.turn_off: button3
  
# (Optional) Control the Orcon via MQTT
mqtt:
  broker: xxx.xxx.xxx.xxx
  port: 1883
  username: "xxx"
  password: "xxx"
  on_message:
    # the away mode triggers the auto mode
    - topic: orcon_mcu/mode_away
      then:
        - switch.turn_on: buttonA
        - delay: 500ms
        - switch.turn_off: buttonA
    - topic: orcon_mcu/mode_auto
      then:
        - switch.turn_on: buttonA
        - delay: 500ms
        - switch.turn_off: buttonA
    # the timer mode triggers the auto mode    
    - topic: orcon_mcu/mode_timer
      then:
        - switch.turn_on: buttonA
        - delay: 500ms
        - switch.turn_off: buttonA
    - topic: orcon_mcu/mode_1
      then:
        - switch.turn_on: button1
        - delay: 500ms
        - switch.turn_off: button1
    - topic: orcon_mcu/mode_2
      then:
        - switch.turn_on: button2
        - delay: 500ms
        - switch.turn_off: button2
    - topic: orcon_mcu/mode_3
      then:
        - switch.turn_on: button3
        - delay: 500ms
        - switch.turn_off: button3
```
</details>

> The remote also has three timer modes: 15/30/60 minutes.
If you want to add these also to your script, check out [this message](https://community.home-assistant.io/t/binary-template-sensor-not-woring/224593/23)  
If you want to read all about the remote possibilities, I placed a link to the Dutch manual in the [References](#references) chapter.

#### Problems with flashing
* Flash succeeds, but it won't connect to my WiFi network.
 <img src="orcon_images/error_flash_ip_address.jpg" alt="IP failed" height="300px"/>
  * Make sure you use a different name for your 2.4 GHz network and another name for your 5 GHz network. The ESP can't connect to a 5 GHz network, but if it has the same name, it still tries to. You can test if that's the case by disabling the 5 GHz network mode on your router and see if the ESP now gets an IP-address correctly.
  <img src="orcon_images/flash_esphome_with_ip.jpg" alt="IP failed" height="300px"/>
* Make sure you see a "SUCCESS" message in the SUMMARY after flashing and not any red error messages.
  * Maybe the indenting is not correct. YAML is strict with a correct indenting. You can try [https://www.yamllint.com](https://www.yamllint.com) to validate. 

---
## Register the remote to the ventilation system

I used the original remote touchpad to pair it with the system.

To register the 15RF Orcon remote as an extra remote to the ventilation system, you need to shut down the power and power up the ventilation system again. For 3 minutes it's now in pairing mode. 
Press the `auto` and `1` buttons at the same time. 
When the LED on the remote starts blinking green and red, it's paired.

If you have another remote, it is still paired and you don't need to pair it again.

Now you can unplug the data cable from the touchpad and connect it to the flat cable. This has no effect on the paired status.

<img src="orcon_images/remote_vs_esp.jpg" alt="Orcon remote connected to the ESP" height="300px" />

---
## Test if it works
### Via MQTT
One way to test if the ESP now works is to send an MQTT message.  
On Windows you can use MQTT Explorer. Send an empty body to topic `orcon_mcu/mode_3` and listen if the system spins up.

### Via Home Assistant
If the ESP is not already auto-discovered by Home Assistant you can go to Integrations and add the ESPHome integration.

[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=esphome)

It will ask you for the IP-address and port number. 
I found the IP-address while flashing the ESP. 
The prefilled port `6053` is just fine. 
If it finds your device, you see this:

<img src="orcon_images/orcon_mcu_in_home_assistant_integrations.jpg" alt="New ESPHome integration in Home Assistant" width="250px" />

When you click on the device link, you see the defined buttons from the script.

<img src="orcon_images/home_assistant_esp.jpg" alt="ESPHome Orcon MCU details" width="500px" />

You can now toggle the switches to test if you can control it now from Home Assistant.

With these controls, it's only one-way communication: you can only send data to the ESP. 
To get feedback on the currently active mode, you also need to read the power consumption of your system.

---
## Read the current mode

### Background

To get the current mode of the ventilation system, you can read the last triggered button from the ESP. The downside is, this will not pick up the signal when another remote is used manually. For that purpose, I use a [BlitzWolf EU SHP-15](../buy/zigbee_smart_socket) Zigbee smart power socket with power measurement for the MVS-15. This will only work if your system uses a normal 240V power adapter and not a Perilex adapter.
Based on the used power, I can determine the current mode, and present that in Home Assistant via MQTT.

| Mode | Power consumption | 
|------|-------------------|
| 1    | 1 - 7             |
| 2    | 8 - 12            |
| 3    | 44 - 48           |

The power consumption for the three different modes, presented in Grafana.

<img src="orcon_images/grafana_power_consumption.jpg" alt="Grafana power consumption" width="500px" />

### My feedback flow
This is how the current mode of the system gets into Home Assistant:

Zigbee Smart power socket -> Zigbee2MQTT -> MQTT -> Node-RED -> Home Assistant

For my smart flows, I use Node-RED, not Home Assistant.

#### Node-RED

This is my flow.

![Node-RED flow](orcon_images/node_red_feedback_mode.jpg)

Explanation of each node:

* **[mqtt in node]** The incoming power socket measurement via MQTT
* **[switch node]** Convert the power to a mode. See the corresponding [table](#background).
* **[4 change nodes]** Set the value to present in Home Assistant.
* **[mqtt in node]** Also read the pressed button directly in Home Assistant via the triggered MQTT topic.
* **[switch node]** Is the current mode different than the current one, continue, otherwise stop. To avoid unneeded message when nothing is changed.
* **[switch node]** Store the new mode.
* **[HA API node]** Reset mode 1
* **[HA API node]** Reset mode 2
* **[HA API node]** Reset mode 3
* **[HA API node]** Set current mode

You can [download this Node-RED flow](orcon_files/node-red_flow.json).

#### Home Assistant

_If you implemented this flow directly in Home Assistant, please [let me know](https://github.com/vdbrink/vdbrink.github.io/issues), so I can add that code also here._

---
## Home Assistant dashboard remotes

I created three different designs which can be used on your own Home Assistant dashboard.

When you press a button, it triggers a service script which sets a message on an MQTT topic. (Calling the Home Assistant entity directly is also possible, of course.)

### Preparations

#### Create 6 helper switches

First, you need to create six helper switches (Via Settings -> Devices & Services -> Helpers) which represent each button on the panel.
These buttons get activated by the Node-RED script to show which mode is the current active mode.

I used these icons:

| Mode      | Icon                         | 
|-----------|------------------------------|
| away      | mdi:home-export-outline      |
| automatic | mdi:autorenew                |
| timer     | mdi:clock-time-seven-outline |
| 1         | mdi:fan-speed-1              |
| 2         | mdi:fan-speed-2              |
| 3         | mdi:fan-speed-3              |

This is what a configured helper switch must look like:

<img src="orcon_images/ha_create_helper_buttons.jpg" alt="Configured helper switch" width="200px" />

#### Current state as sensor

Based on the used power, you can create a custom sensor which indicates if the ventilation system is activated based on the power usage.

Go to Home Assistant -> Developer tools and search for the entity that reads out the power of the smart plug. 
Something like `sensor.xxxx_power`.

Now create a new sensor.\
Go to Home Assistant -> Devices & services -> Helpers -> Create Helper -> Template -> Template a sensor

In State Template, you can use the following code.
The power consumption of SPEED 1, SPEED 2 and AWAY is close together, so this simple template does not distinguish between them. See the [power table](#background) for the values I measured per mode.

Only SPEED 3 uses clearly more power.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor with the current ventilation mode based on power usage
{% set p = states('sensor.xxxx_power') | float(-1) %}
{% if p >= 30 %}
SPEED 3
{% elif p >= 0 %}
LOW
{% else %}
UNKNOWN
{% endif %}
{% endraw %}
```

After that, go to: Home Assistant -> Dashboard -> Edit -> Add Card -> Entities

#### Script to trigger the ESP

To act on a button press, I created for each mode a script which triggers the ESP via MQTT. It also directly sets the selected mode on topic `orcon_mcu/mode`. 
I read this topic in Node-RED to give direct feedback to Home Assistant. Otherwise, this feedback takes a while because then you have to wait until the power usage reaches the level of the selected mode.

<details markdown="1">
  <summary><b>> Click here to see the corresponding scripts.yaml code >></b></summary>

```yaml
# Source code by vdbrink.github.io
# Script to switch the ventilation mode via MQTT
switch_orcon_mode_1:
  alias: switch_orcon_mode_1
  sequence:
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode_1
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode
        payload: '1'
  mode: single
switch_orcon_mode_2:
  alias: switch_orcon_mode_2
  sequence:
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode_2
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode
        payload: '2'
  mode: single
switch_orcon_mode_3:
  alias: switch_orcon_mode_3
  sequence:
    - service: mqtt.publish
      data:
        topic:
          orcon_mcu/mode_3
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode
        payload: '3'
  mode: single
switch_orcon_mode_auto:
  alias: switch_orcon_mode_auto
  sequence:
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode_auto
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode
        payload: 'auto'
  mode: single
switch_orcon_mode_timer:
  alias: switch_orcon_mode_timer
  sequence:
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode_timer
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode
        payload: 'timer'
  mode: single
switch_orcon_mode_away:
  alias: switch_orcon_mode_away
  sequence:
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode_away
    - service: mqtt.publish
      data:
        topic: orcon_mcu/mode
        payload: 'away'
  mode: single
```
</details>

### My 3 designs

I created three different designs to see which looks the best for me.

In my first two designs, you also get feedback and see what's the current active mode by the colored icon on the bottom row. You can't see it if someone used one of the top buttons.


#### Design 1: Home Assistant buttons

This design uses the six created helper toggles which operate as buttons, and they are placed with multiple horizontal and vertical stacks in the right position in the same layout as the original Orcon remote.

![Home Assistant buttons](orcon_images/home_assistant_orcon_remote_d1.jpg)

<details markdown="1">
  <summary><b>> Click here to see the service scripts YAML >></b></summary>

```yaml
# Source code by vdbrink.github.io
# Vertical and horizontal stacks with buttons to control the Orcon ventilation modes
# Dashboard card code
type: vertical-stack
cards:
  - type: horizontal-stack
    cards:
      - type: button
        name: Orcon ventilatie
        icon_height: 0px
        show_icon: false
  - type: horizontal-stack
    cards:
      - type: button
        name: Away
        entity: input_boolean.orcon_mode_away
        tap_action:
          action: call-service
          service: script.switch_orcon_mode_away
        icon: mdi:home-export-outline
        icon_height: 50px
        show_name: false
      - type: button
        name: Auto
        entity: input_boolean.orcon_mode_auto
        tap_action:
          action: call-service
          service: script.switch_orcon_mode_auto
        icon: mdi:autorenew
        icon_height: 50px
        show_name: false
      - type: button
        name: Timer
        entity: input_boolean.orcon_mode_timer
        tap_action:
          action: call-service
          service: script.switch_orcon_mode_timer
        icon: mdi:clock-time-seven-outline
        icon_height: 50px
        show_name: false
  - type: horizontal-stack
    cards:
      - type: button
        entity: input_boolean.orcon_mode_1
        tap_action:
          action: call-service
          service: script.switch_orcon_mode_1
        icon: mdi:fan-speed-1
        icon_height: 50px
        show_name: false
      - type: button
        entity: input_boolean.orcon_mode_2
        tap_action:
          action: call-service
          service: script.switch_orcon_mode_2
        icon: mdi:fan-speed-2
        icon_height: 50px
        show_name: false
      - type: button
        entity: input_boolean.orcon_mode_3
        tap_action:
          action: call-service
          service: script.switch_orcon_mode_3
        icon: mdi:fan-speed-3
        icon_height: 50px
        show_name: false
```
</details>

#### Design 2: Black panel

This black panel design is created with a `picture-element` with a black background image. The helper switches are relatively positioned.  

![Black panel](orcon_images/home_assistant_orcon_remote_d2.jpg)


<details markdown="1">
  <summary><b>> Click here to see the corresponding dashboard YAML >></b></summary>

You have to place the [background image](../homeassistant/images/black.png) in the Home Assistant `www` directory.

```yaml
# Source code by vdbrink.github.io
# Service buttons to control the Orcon ventilation system
# Dashboard card code
type: picture-elements
image: /local/black.png
aspect_ratio: 6x2
elements:
  - type: service-button
    title: orcon ventilation
    service: homeassistant.empty
    service_data:
      entity_id: group.all_lights
    entity: input_boolean.orcon_mode_away
    style:
      top: 20%
      left: 30%
  - type: state-icon
    name: Away
    entity: input_boolean.orcon_mode_away
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_away
    icon: mdi:home-export-outline
    icon_height: 100px
    show_name: false
    style:
      top: 40%
      left: 10%
  - type: state-icon
    name: Auto
    entity: input_boolean.orcon_mode_auto
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_auto
    icon: mdi:autorenew
    icon_height: 50px
    show_name: false
    style:
      top: 40%
      left: 30%
  - type: state-icon
    name: Timer
    entity: input_boolean.orcon_mode_timer
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_timer
    icon: mdi:clock-time-seven-outline
    icon_height: 50px
    show_name: false
    style:
      top: 40%
      left: 50%
  - type: state-icon
    entity: input_boolean.orcon_mode_1
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_1
    icon: mdi:fan-speed-1
    icon_height: 50px
    show_name: false
    style:
      top: 70%
      left: 10%
  - type: state-icon
    entity: input_boolean.orcon_mode_2
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_2
    icon: mdi:fan-speed-2
    icon_height: 50px
    show_name: false
    style:
      top: 70%
      left: 30%
  - type: state-icon
    entity: input_boolean.orcon_mode_3
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_3
    icon: mdi:fan-speed-3
    icon_height: 50px
    show_name: false
    style:
      top: 70%
      left: 50%
  - type: state-label
    entity: sensor.orcon_orcon_state
    icon_height: 50px
    show_name: false
    style:
      top: 60%
      left: 70%
```
</details>

#### Design 3: Original remote

This design is a photo of the original remote with transparent buttons defined on the place of the actual buttons.
In this design, you can't see the current mode.

<img src="orcon_images/home_assistant_orcon_remote_d3.jpg" width="500px" alt="Original remote" />

To use this image on your dashboard, you have to place the [remote panel photo](orcon_files/orcon_15rf_remote.jpg) and a [black square image](../homeassistant/images/black.png) in the Home Assistant `www` directory.
The black square is a placeholder to define an area to click.

<details markdown="1">
  <summary><b>> Click here to see the corresponding dashboard YAML >></b></summary>

```yaml
# Source code by vdbrink.github.io
# Orcon remote control photo and clickable areas
# Dashboard card code
type: picture-elements
image: /local/orcon_15rf_remote.jpg
elements:
  - type: image
    entity: input_boolean.orcon_away
    title: Mode away
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_away
      service_data: {}
      target: {}
    style:
      top: 30%
      left: 30%
      width: 20%
      height: 20%
    state_filter:
      'on': opacity(0%)
      'off': opacity(0%)
  - type: image
    entity: input_boolean.orcon_auto
    title: Mode auto
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_auto
      service_data: {}
      target: {}
    style:
      top: 30%
      left: 50%
      width: 20%
      height: 20%
    state_filter:
      'on': opacity(0%)
      'off': opacity(0%)
  - type: image
    entity: input_boolean.orcon_timer
    title: Mode timer
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_timer
      service_data: {}
      target: {}
    image: /local/black.png
    style:
      top: 30%
      left: 70%
      width: 20%
      height: 20%
    state_filter:
      'on': opacity(0%)
      'off': opacity(0%)
  - type: image
    entity: input_boolean.orcon_mode_1
    title: Mode 1
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_1
      service_data: {}
      target: {}
    image: /local/black.png
    style:
      top: 65%
      left: 30%
      width: 20%
      height: 20%
    state_filter:
      'on': opacity(0%)
      'off': opacity(0%)
  - type: image
    entity: input_boolean.orcon_mode_2
    title: Mode 2
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_2
      service_data: {}
      target: {}
    image: /local/black.png
    style:
      top: 65%
      left: 50%
      width: 20%
      height: 20%
    state_filter:
      'on': opacity(0%)
      'off': opacity(0%)
  - type: image
    entity: input_boolean.orcon_mode_3
    title: Mode 3
    tap_action:
      action: call-service
      service: script.switch_orcon_mode_3
      service_data: {}
      target: {}
    image: /local/black.png
    style:
      top: 65%
      left: 70%
      width: 20%
      height: 20%
    state_filter:
      'on': opacity(0%)
      'off': opacity(0%)
```
</details>

---

### Additional cards

#### Temperatures and humidity gauges

<img src="orcon_images/gauges.jpg" alt="Temperatures and humidity gauges" width="250px">


<details markdown="1">
  <summary><b>> Click here to see the corresponding dashboard gauge YAML >></b></summary>

```yaml
# Source code by vdbrink.github.io
# Gauge cards with the room temperatures
# Dashboard card code
type: vertical-stack
cards:
- type: horizontal-stack
  cards:
    - type: gauge
      entity: sensor.temp5_temperature_rounded
      needle: true
      min: 15
      max: 35
      severity:
      green: 10
      yellow: 0
      red: 26
    - type: gauge
      entity: sensor.temp5_humidity_rounded
      needle: true
      severity:
      green: 45
      red: 60
      min: 45
      max: 100
- type: horizontal-stack
  cards:
    - type: gauge
      entity: sensor.temp9_temperature_rounded
      needle: true
      min: 15
      max: 35
      severity:
      green: 10
      yellow: 0
      red: 26
- type: horizontal-stack
  cards:
    - type: gauge
      entity: sensor.temp9_humidity_rounded
      needle: true
      severity:
      red: 30
      green: 45
      min: 30
      max: 100
    - type: gauge
      entity: sensor.temp2_humidity_rounded
      needle: true
      severity:
      green: 45
      red: 60
      min: 45
      max: 100
```
</details>

#### Grafana

I run Grafana where I can visualize the power consumption of my ventilation-related devices, such as the ventilation system itself, but also the washing machine and dryer.

I integrated the exported Grafana dashboard in a vertical stack to stick them together in the dashboard.

[//]: # (For more details about this integration see [How to add Grafana dashboards to Home Assistant]&#40;../homeassistant/homeassistant_dashboard_grafana&#41;)

<img width="250px" src="orcon_images/grafana_dashboards.jpg" alt="Grafana dashboards">

This is the corresponding YAML.
```yaml
# Source code by vdbrink.github.io
# Iframe cards with Grafana panels with the ventilation and temperature history
# Dashboard card code
type: vertical-stack
cards:
  - type: iframe
    url: >-
      http://<ip>/<url1>?orgId=1&panelId=2&refresh=1m
    aspect_ratio: 50%
  - type: iframe
    ...
```

---
## Triggers

### Sensors and actuators

The system can automatically be controlled by different types of sensors and actuators:
- The original 15RF remote.
- A CO2 sensor (Not used in my setup). You can create one yourself [SenseAir S8 CO2 sensor](co2_senseair_s8_sensor).
- A temperature and humidity sensor ([Aqara WSDCGQ11LM](/buy/zigbee_temperature_sensor)) in the cooker hood above the stove.
- A temperature and humidity sensor also somewhere else in the kitchen as reference. The humidity in the summer can be very low, but in autumn very high for the whole day. In my experience, if you use fixed values, to control the system, it can be that it will never drop below the 60%.

<img src="orcon_images/stove.jpg" alt="Temperature above the stove" width="500px" />
  
- A temperature and humidity sensor ([Aqara WSDCGQ11LM](/buy/zigbee_temperature_sensor)) in the shower. I placed it in the extraction tube right above the shower. With the hole to measure the data pointed up.
- I also have a reference sensor outside the bathroom as reference data.

<img src="orcon_images/in_ventilation_shower.jpg" alt="Sensor in the extraction" width="500px" />

### Automation script

I store my sensor data in an influxDB database which gives me the possibility to visualize all the data together in a Grafana dashboard.

Here you can see, one of my first scripts, the Orcon is automatically activated (yellow line) after the humidity in the shower is more than 70%, and it automatically shuts down when it's lower than 55%. 

<img src="orcon_images/grafana_shower_humidity.jpg" alt="Automatically controlled based on humidity" width="500px" />

#### Flow description

<img src="../node-red/images/node-red_logo.png" alt="Node-RED logo" width="100px" style="float:right" />
I created the following flow in Node-RED: 
If all the criteria are valid, a trigger is sent to the Orcon to shut it down. If one of the criteria is not valid, it stops the checks and sets a custom sensor with the reason why the Orcon is still active.

Every 15 minutes this flow is triggered.

**Bathroom checks:**
* Is the dryer not active? 
  * The dryer is in the bathroom and produces a lot of heat.
* Is the humidity in the bathroom less than 70%?
  * If someone is in the shower, the humidity reaches 100%.
* Is the difference between the humidity in- and outside the bathroom less than 7%?
  * You can't work with fixed values; it can be that it will never drop below 60%, especially in autumn.
* Is the bathroom temperature less than 26 degrees?
  * This can be caused by the dryer or taking a shower.

<br/>

**Kitchen cooker hood checks:**
* Is the humidity in the kitchen cooker hood less than 70%?
  *  When you heat food on the stove, the humidity can rise and drop.
* Is the difference between the humidity in- and outside the cooker hood less than 7%?
  *  When you heat food on the stove, the humidity will drop.
* Is the cooker hood temperature lower than 26 degrees?
    * This can be caused by cooking on the stove.

<br/>

**Other checks:**
* Is the Orcon started (manually) more than 10 minutes ago?
  * It can be that the Orcon is started manually with the normal remote. Then it doesn't match all the previous criteria, but you still want to run it for some other reason.
* Is the VOC level in the toilet low enough? (Not in my setup)
* Is the CO2 level low enough? (Not in my setup)
* Is the Orcon still activated?
  * If the last check also matches, it can be shut down.

#### The Node-RED flow
This is the corresponding flow in Node-RED.

<a href="orcon_images/script_node-red.png" target="_blank">
<img src="orcon_images/script_node-red.png" alt="Node-RED flow" width="100%" />
</a>

---
## Possible improvements
- Power the remote from the ESP
- Register the remote to the system via the ESP
- Activate the system based on toilet usage via a [VOC sensor](/buy/zigbee_air_quality_sensor)
- Show the current mode in design 3

---
## Other approaches to control it
There are other projects that use other ways to control the Orcon ventilation system.

### Clone the remote signals
The Orcon remote uses a CC1101 RF module which does the RF wireless communication over 868,3 MHz. 
I tried to catch the remote signals with an [RTL-SDR dongle](/buy/esphome_diy#rtl-sdr-radio-sniffer-for-433-and-868-mhz) and resend it. 
This didn't work and around the same time I found out it uses a two-way communication system called "Honeywell Ramses II".
At that time, there was no open implementation of it. 
Now there are. This approach stopped here for me.

### Directly control the motor
Other projects use a 0 - 10V PWM dimmer to overrule the voltage directly on the motor.

[OrconWifiController by Hubert-Jan Hickinson](https://github.com/hubertjanhickinson/OrconWifiController)

---
## References

More information about this subject.

[The base of my implementation](https://community.home-assistant.io/t/binary-template-sensor-not-woring/224593)

[Dutch forum, Tweakers.net, about this subject with multiple solutions](https://gathering.tweakers.net/forum/list_messages/1806429)

[Orcon 10RHB product page](https://orcon.nl/product/compact-10rhb/)

[Orcon remote 15RF manual Dutch](https://orcon.nl/download/3933/?tmstv=1681999960)

[Same project by Elvin Luff](https://elvinhome.io/blog/articles-3/hacking-my-rental-apartment-s-ventilation-to-be-smart-orcon-15rf-remote-23) 
He soldered the ESP directly to the remote to make it more compact. 

---
## Credits

This info helped me to eventually realize my implementation.

[Frank for sharing (t)his project](https://community.home-assistant.io/t/binary-template-sensor-not-woring/224593)
    
[tweakerVdR for sharing his HA code](https://gathering.tweakers.net/forum/view_message/66345082)


---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/esphome/orcon_mechanic_ventilation_faq">
<img src="/esphome/orcon_images/orcon_15rf_remote.jpg" alt="Orcon 15RF remote" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">FAQ</span><strong>Orcon ventilation with Home Assistant FAQ</strong><p>Short answers to common questions about compatible models, hardware, pairing and automations.</p></div>
</a>
<a class="hp-card hp-tile" href="/buy/zigbee_presence_sensor">
<img src="/buy/images_zigbee/aqara_fp300.avif" alt="Aqara FP300 Zigbee presence sensor" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Best Buy Tips</span><strong>Zigbee presence sensors</strong><p>Detect if someone is in the room, even when they sit still.</p></div>
</a>
<a class="hp-card hp-tile" href="/esphome/co2_scd40">
<img src="/esphome/images_scd40/SCD40_co2_with_cable.webp" alt="SCD40 CO2 sensor with cable" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">ESPHome</span><strong>SCD40 CO2 sensor</strong><p>Build your own CO2 sensor, based on the SCD40 sensor.</p></div>
</a>
<a class="hp-card hp-tile" href="/buy/esphome_diy">
<img src="/esphome/images/esphome.png" alt="ESPHome logo" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Best Buy Tips</span><strong>ESPHome DIY sensors</strong><p>Where to buy the sensors and tools to build your own ESPHome sensors.</p></div>
</a>
</div>
