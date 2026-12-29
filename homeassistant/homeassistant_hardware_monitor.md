---
title: "Home Assistant: Hardware monitor"
description: "Monitor server temperature, CPU, disk and memory in Home Assistant by pushing system sensors to MQTT."
category: Home Assistant
tags: [HACS, Home Assistant, dashboard, sensor, temperature, hardware, HA Marketplace]
image: /homeassistant/images/system_monitor.png
permalink: /homeassistant/homeassistant_hardware_monitor
last_modified_at: 2026-12-29
---

# Home Assistant: Hardware monitor

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;" alt="Home Assistant logo" height="100px"></a>

Here you find a Home Assistant (lovelace) dashboard to monitor your server hardware.

Git repository: [https://github.com/Sennevds/system_sensors](https://github.com/Sennevds/system_sensors)

---

## Table of Contents
<!-- TOC -->
* [Intro](#introduction)
* [Setup](#setup)
* [MQTT](#mqtt)
* [Dashboard](#dashboard)
<!-- TOC -->

---

## Introduction

<img src="images/system_monitor.png" alt="System monitor" style="float:right" width="180px">

I want to monitor how my server is doing in use of resources.

How does adding a new specific docker container impact the load on my server?

I was looking for a script that monitors temperature, CPU, disk, memory and pushes that to MQTT.

From MQTT, it's easy to load it into Home Assistant to create a presentation of it and with Node-RED to create alerts when it reaches a maximum value.

---
## Setup

I can copy the steps, but it's easier to just follow the installation instructions on the [site](https://github.com/Sennevds/system_sensors#installation)

I use these values in the `settings.yaml` file.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Settings of the hardware monitor script
# settings.yaml
mqtt:
  hostname: 127.0.0.1
  port: 1883
  user: <username>
  password: <password>
deviceName: monitor
client_id: monitor
timezone: Europe/Amsterdam
update_interval: 60
sensors:
  temperature: true
  clock_speed: true
  disk_use: true
  memory_use: true
  cpu_usage: true
  load_1m: true
  load_5m: true
  load_15m: true
  net_tx: false
  net_rx: false
  swap_usage: false
  power_status: true
  last_boot: true
  hostname: false
  host_ip: false
  host_os: false
  host_arch: false
  last_message: false
  updates: false
  wifi_strength: false
  wifi_ssid: false
{% endraw %}
```

---
## MQTT

When the script is running fine it will push every minute a message to topic `system-sensors/sensor/monitor/state`
and it will look like this:

<img src="images/system_monitor_mqtt.png" alt="System monitor" width="500px">

This is an example of the payload:

```yaml
{% raw %}
# Source code by vdbrink.github.io
# MQTT payload with the hardware monitor values
{
  "temperature" : "50.6",
  "clock_speed" : "1500",
  "disk_use"    : "70.6",
  "memory_use"  : "52.6",
  "cpu_usage"   : "18.5",
  "load_1m"     : "1.07",
  "load_5m"     : "0.95",
  "load_15m"    : "0.99",
  "last_boot"   : "2022-09-11T23:09:42+02:00"
}
{% endraw %}
```

---
## Dashboard

On the GitHub page, there is an example card to present the data nicely.

I modified it a bit, and mine look like this.\
It's using the HACS cards:
*  `vertical-stack-in-card`,
   install this integration via this button\
   [![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ofekashery&repository=vertical-stack-in-card&category=integration)
* `mini-graph-card`,
   install this integration via this button\
   [![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=kalkih&repository=mini-graph-card&category=integration)
* `bar-card`,
  install this integration via [this way](https://github.com/custom-cards/bar-card#installation) (no easy button installation possible)

<img src="images/system_monitor.png" alt="System monitor" width="500px">

This is the corresponding Home Assistant YAML code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# System monitor dashboard with mini-graph cards for the CPU, memory, disk, temperature and load values
# Dashboard card code
type: custom:vertical-stack-in-card
title: System Monitor
cards:
  - type: horizontal-stack
    cards:
      - type: custom:mini-graph-card
        entities:
          - sensor.monitor_cpu_usage
        name: CPU
        line_color: '#3123b9'
        line_width: 2
        hours_to_show: 24
      - type: custom:mini-graph-card
        entities:
          - sensor.monitor_temperature
        name: Temp
        line_color: '#d080b9'
        line_width: 2
        hours_to_show: 24
  - type: custom:mini-graph-card
    entities:
      - sensor.monitor_memory_use
    name: memory
    line_color: '#2980b9'
    line_width: 2
    hours_to_show: 24
  - type: custom:bar-card
    entity: sensor.monitor_cpu_usage
    name: CPU
    positions:
      icon: outside
      name: inside
    color: '#3123b9'
  - type: custom:bar-card
    entity: sensor.monitor_memory_use
    name: RAM
    positions:
      icon: outside
      name: inside
  - type: custom:bar-card
    entity: sensor.monitor_disk_use
    name: HDD
    positions:
      icon: outside
      name: inside
    color: '#00ba6a'
  - type: entities
    entities:
      - sensor.monitor_last_boot
{% endraw %}
```

enjoy!

---

[<< See also my other Home Assistant dashboard examples](/homeassistant/)