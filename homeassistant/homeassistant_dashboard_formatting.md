---
title: "Home Assistant dashboard: Formatting"
description: "Home Assistant dashboard formatting tips: round temperatures and other sensor values to fewer decimals with simple template and card settings."
category: Home Assistant
tags: [Home Assistant, dashboard, temperature]
permalink: /homeassistant/homeassistant_dashboard_formatting
last_modified_at: 2026-12-29
---

# Home Assistant dashboard: Formatting

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float:right;padding-left:20px" alt="Home Assistant logo" height="100px"></a>

Here you find Home Assistant (lovelace) dashboard examples which you can easily add to your own dashboards.
<br/><br/><br/>

---
## Table of Contents
<!-- TOC -->
* [Rounded temperature sensors](#rounded-temperature-sensors)
<!-- TOC -->

---

## Rounded temperature sensors

What is the added value of one decimal for a temperature? Especially when you show multiple temperatures close to each other, this is only distracting. To create a clean presentation, you can show the rounded value.

Create a new sensor only with the rounded temperature to an integer value.
Here we create a new sensor called `sensor.temp1_temperature_rounded`

The value of 24.3 will round to 24 and 24.6 will round to 25.

![Rounded temperature value](images/rounded_value.png)
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor which rounds the temperature to a whole number
# configuration.yaml
template:
  - sensor:
      - name: "Temp1 temperature rounded"
        unique_id: temp1_temperature_rounded
        unit_of_measurement: "°C"
        state: "{{ states('sensor.temp_woonkamer') | round(0) }}"
{% endraw %}
```

---

[<< See also my other Home Assistant dashboard examples](/homeassistant/)