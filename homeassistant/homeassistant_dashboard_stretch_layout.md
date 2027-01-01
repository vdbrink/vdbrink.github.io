---
title: "Home Assistant dashboard: Stretch Display Layout"
description: "Home Assistant dashboard layout for a long, portable stretched widescreen display: big readable text for room and house status that you can see from a distance."
category: Home Assistant
tags: [HACS, Home Assistant, dashboard, temperature, CO2, tablet, theme, stretch display, HA Marketplace, kiosk]
#image: /homeassistant/images_layout_stretch/ha_layout_stretch_banner.png
permalink: /homeassistant/homeassistant_dashboard_stretch_layout
last_modified_at: 2027-01-01
---

# Home Assistant dashboard:<br>Stretch Display Layout

<br>

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="margin-left:20px;float: right" alt="Home Assistant logo" height="100px"></a>
I bought a long-stretched small 8.8" display to directly show my room and important house status on it.

The default Home Assistant dashboard elements show text that is not big enough when you look at it from a distance.
That's why I created **two custom themes** (to test which looks better) for more contrast and fewer element borders.
I also modified several dashboard elements to show the text bigger.

On this page, I describe how I created the different elements with the corresponding YAML code.
You can copy-paste if you want to reuse it for yourself.

This is what the dashboard looks like on the display:

<a href="/projects/images_stretch_display/office_display_closeup.jpg">
<img src="/projects/images_stretch_display/office_display_closeup.jpg" alt="stretch display close-up" height="400px" />
</a>

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/projects/stretch_display">
<img src="/projects/images_stretch_display/stretch_display.webp" alt="8.8 inch stretch display" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Hardware Setup</span><strong>Stretch display hardware</strong><p>See here how I set up the hardware for this display.</p></div>
</a>
</div>

---
## Table of Contents
<!-- TOC -->
  * [Introduction](#introduction)
  * [Hide top toolbar](#hide-top-toolbar)
  * [Custom themes](#custom-themes)
  * [Dashboard elements](#dashboard-elements)
    * [Time and date](#time-and-date)
    * [Room temperature](#room-temperature)
    * [CO2](#co2)
    * [Humidity](#humidity)
    * [News headline](#news-headline)
    * [Conditional elements](#conditional-elements)
    * [Gauge](#gauge)
  * [Related articles](#related-articles)
<!-- TOC -->

---

## Introduction

 <img src="images_layout_stretch/office_display_charamel.jpg" alt="stretched caramel theme" height="600px" style="float:right;margin-left:15px;"/>
I wanted a display to show the current room health information and other live data around the house.

Now I show the following data on this stretched display:
* Room temperature (+graph), CO2 (+graph), humidity, room heater status, chair occupancy time,
* Time & date, news headline.
* Outside temperature, rain is expected.
* I also have many **Conditional elements**.
  By default, they are not visible; they only become visible when they have a noticeable state.
  * Camera stream if someone is at the front door.
  * CO2 value too high.
  * Temperature is too high.
  * Front-/back-/office door opened.
  * Heater is on.
  * Rain is expected.

<!--
And a display to show the current and expected weather conditions.

With one look at the screen, I wanted to directly see the state.
By default, the font size of the default theme is too small, the contrast is too low, and the card borders are too distracting.
-->
I created and tested two different themes to see which one works best.

---

## Hide top toolbar

We want to hide this top menu by default.

<img src="images_layout_stretch/hide_top_menu.png" alt="hide top menu" width="400px" />

<br>

Install the **kiosk-mode** integration via this button\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=NemesisRE&repository=kiosk-mode&category=integration)

To set these properties, select the three dots in the top right and select `Raw configuration editor`.

<img src="images_layout_stretch/raw_config_editor.png" alt="Raw configuration editor" height="200px" />
<img src="images_layout_stretch/kiosk_mode.png" alt="kiosk mode" height="200px" />

See all possible configuration parameters at https://github.com/NemesisRE/kiosk-mode

Defining only `hide_header` is enough.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Dashboard raw configuration which hides the top header (kiosk mode)
# Raw configuration editor
kiosk_mode:
  hide_header: true
views:
  ...
{% endraw %}
```

To show the top toolbar again, add `?disable_km=` to the URL.

---

## Custom themes

I created two custom themes for this project to see which has the best contrast and best looks.

* Stretch Caramel: This theme uses black and caramel color as contrast colors.
* Stretch Dark: This theme uses all black and other contrast colors with the same card background as normal background.
  Only subtle lines to split elements from each other.

<br>

| Stretch Caramel                                                                                                   | Stretch Dark                                                                                              |
|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| <br><img src="images_layout_stretch/office_display_charamel.jpg" alt="stretched caramel theme" height="600px" /> | <br><img src="images_layout_stretch/office_display_dark.jpg" alt="stretched dark theme" height="600px" /> |
| [download stretch_charamel.yaml](themes/stretch_charamel.yaml)                                                    | [download stretch_dark.yaml](themes/stretch_dark.yaml)                                                    |

### Reload theme after update

* Go to `Developer tools`.
* Go to tab `Actions`.

 You can quickly go there via this link:
[![Open Developer tools: actions](https://my.home-assistant.io/badges/developer_services.svg)](https://my.home-assistant.io/redirect/developer_services/)
* Select `Home Assistant Frontend: Reload themes`.
* Press the button `Perform action`.

<br>

Or create a button on your dashboard to trigger the reload of the themes.

```yaml
{% raw %}
type: custom:button-card
entity: zone.home
icon: mdi:restart
name: Theme Restart
tap_action:
  action: call-service
  service: frontend.reload_themes
  {% endraw %}
```

---
## Dashboard elements

Here I describe how I realized the different elements that are visible on this stretched display.

I added some custom CSS to the dashboard elements if I couldn't get it right via the theme.

* [Time and date](#time-and-date)
* [Room temperature](#room-temperature)
* [CO2](#co2)
* [Humidity](#humidity)
* [News headline](#news-headline)
* [Conditional elements](#conditional-elements)
    * [Temperature too high](#temperature-too-high)
    * [Camera stream](#camera-stream)
* [Gauge](#gauge)
* [Flexible Horseshoe card](#flexible-horseshoe-card)

### Time and date

I want the time and date visible in a large font size.

<img src="images_layout_stretch/clock.png" alt="Clock and date" width="400px" />

For the current time, I don't use a sensor, just the current time.
With some extra CSS, the size is bigger now.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Mushroom title card with the current time in a large font
# Dashboard Mushroom title card code for the time
- type: custom:mushroom-title-card
  title: '{{now().strftime(''%H:%M'')}}'
  alignment: center
  card_mod:
    style: |
      ha-card {
        --title-font-size: 90px !important;
      }
 {% endraw %}
```

For the current date, I use a [custom sensor](homeassistant_dashboard_date_time#inline-time-and-date-dutch-format) with translated (to Dutch) spelled out day and month as text.
With some extra CSS, the size is bigger now.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Mushroom title card with the formatted date sensor
# Dashboard Mushroom title card code for the date
- type: custom:mushroom-title-card
  title: {{states('sensor.date_only_formatted')}}
  alignment: center
  card_mod:
    style: |
      ha-card {
        --title-font-size: 30px !important;
      }
{% endraw %}
```

---

### Room temperature

#### Colored line

For the current room temperature, I used my own [DIY ESPHome CO2, temperature, humidity sensor](/esphome/co2_scd40).

<a href="images_layout_stretch/temperature_graph.png">
<img src="images_layout_stretch/temperature_graph.png" alt="temperature graph" width="450px" />
</a>

This card requires the Marketplace (HACS) integration `mini-graph-card`.
Install this integration via this button\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=kalkih&repository=mini-graph-card&category=integration)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Mini-graph card with the room temperature
# Dashboard mini-graph card code with a colored line
type: custom:mini-graph-card
entities:
  - sensor.espscd40_co2_temperature
show:
  labels: true
hours_to_show: 4
points_per_hour: 24
color_thresholds:
  - value: 15
    color: "#0000FF"
  - value: 18
    color: "#008000"
  - value: 20
    color: "#f39c12"
  - value: 21
    color: "#d35400"
  - value: 23
    color: "#c0392b"
{% endraw %}
```

#### Multiple lines

One line for a fixed 23 value, one for the room temperature on one side and one for the temperature on the other side of the room.

<a href="images_layout_stretch/temperature_graph_multiple_lines.png">
<img src="images_layout_stretch/temperature_graph_multiple_lines.png" alt="multiple temperatures graph" width="450px" />
</a>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# History graph card with three lines
# Dashboard history graph card code with multiple lines
type: history-graph
entities:
  - entity: sensor.espscd40_co2_temperature
  - entity: sensor.temp_temperature
  - entity: sensor.temp_value_23
hours_to_show: 4
{% endraw %}
```

---

### CO2

#### Colored line

For the current CO2 value in the room, I used my own [DIY ESPHome CO2, temperature, humidity sensor](/esphome/co2_scd40).

<a href="images_layout_stretch/co2_graph.png">
<img src="images_layout_stretch/co2_graph.png" alt="CO2 graph" width="450px" />
</a>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Mini-graph card with the room CO2 value
# Dashboard mini-graph card code with a colored line
type: custom:mini-graph-card
entities:
  - sensor.scd40_co2
show:
  labels: true
hours_to_show: 4
points_per_hour: 24
color_thresholds:
  - value: 400
    color: "#008000"
  - value: 800
    color: "#0000FF"
  - value: 1000
    color: "#f39c12"
  - value: 1200
    color: "#d35400"
  - value: 2000
    color: "#c0392b"
{% endraw %}
```

#### Multiple lines

<a href="images_layout_stretch/co2_multiple_lines.png">
<img src="images_layout_stretch/co2_multiple_lines.png" alt="CO2 multiple lines graph" width="450px" />
</a>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# History graph card with the CO2 value
# Dashboard history graph card code with multiple lines
type: history-graph
entities:
- entity: sensor.scd40_co2
- entity: sensor.co2_value_1200
- entity: sensor.co2_value_1500
- entity: sensor.co2_value_800
  logarithmic_scale: false
  hours_to_show: 4
  title: Co2 level
{% endraw %}
```

---

### Humidity

For the current room humidity, I used my own [DIY ESPHome CO2, temperature, humidity sensor](/esphome/co2_scd40).

<a href="images_layout_stretch/humidity.png">
<img src="images_layout_stretch/humidity.png" alt="humidity graph" width="450px" />
</a>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# History graph card with the room humidity
# Dashboard history graph card code for the humidity
type: history-graph
entities:
    - entity: sensor.espscd40_co2_humidity
hours_to_show: 4
{% endraw %}
```

---
### News headline

For the latest news,
I used the [web scraper](homeassistant_web_scraper) to create a sensor based on the news website headline.

<a href="images_layout_stretch/headline.png">
<img src="images_layout_stretch/headline.png" alt="news headline" width="450px" />
</a>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Dashboard markdown card code for the news headline
type: markdown
content: |
  {{ states('sensor.web_scrape') }}
card_mod:
  style:
    ha-markdown:
      $: |
        p {
          font-size: 30px;
          line-height: 35px;
        }
{% endraw %}
```

---
### Conditional elements

#### Mushrooms


```yaml
{% raw %}
# Source code by vdbrink.github.io
# Dashboard Mushroom chips card code with conditions
- type: custom:mushroom-chips-card
    chips:
        - type: conditional
          conditions:
            - entity: sensor.knmi_weercode
              state_not: Code groen
          chip:
            type: template
            icon: mdi:weather-lightning-rainy
            icon_color: |-
              {% if is_state('sensor.knmi_weercode', 'Code groen') %}
                 green
              {% elif is_state('sensor.knmi_weercode', 'Code geel') %}
                 yellow
              {% elif is_state('sensor.knmi_weercode', 'Code rood') %}
                 red
              {% else %}
                 1C1C1C
              {% endif %}
            entity: sensor.knmi_weercode
            content: ""
            tap_action:
              action: url
              url_path: https://www.knmi.nl/nederland-nu/weer/waarschuwingen/zuid-holland
            card_mod: null
          - type: conditional
            conditions:
              - entity: binary_sensor.rain_expected_2
                state: "on"
                content: ""
            chip:
              type: template
              entity: binary_sensor.rain_expected_2
              icon: mdi:weather-pouring
              icon_color: red
              content: ""
          - type: conditional
            conditions:
              - entity: binary_sensor.rain_expected_2
                state: "on"
                content: ""
            chip:
              type: entity
              icon: mdi:clock
              icon_color: blue
              entity: sensor.rain_expected_time
          - type: entity
            entity: sensor.tempest_temperature_feels_like_rounded
            icon: mdi:hand-back-right
            tap_action:
              action: navigate
              navigation_path: /lovelace-diverse/test2
          - type: entity
            entity: sensor.office_chair_occupancy
          - type: conditional
            conditions:
              - entity: switch.blitzsmartplug23
                state: "on"
                content: ""
            chip:
              type: entity
              icon_color: red
              entity: switch.blitzsmartplug23
- type: conditional
  conditions:
    - condition: numeric_state
      entity: sensor.scd40_co2
      above: 800
  card:
    type: entities
    entities:
      - entity: sensor.scd40_co2
    card_mod:
      style: |
        ha-card {
           --ha-card-background:
          {% if states('sensor.scd40_co2') | int > 800 %}
           #ff4500;
          {% elif states('sensor.scd40_co2') | int > 1000 %}
           #ff4500;
          {% elif states('sensor.scd40_co2') | int > 1200 %}
           #ffd700;
          {% else %}
           #008000;
          {% endif %}
          --paper-item-icon-color:black;
          color: black;
          font-size: 25px;
          font-weight: bold;
         }
- type: conditional
  conditions:
    - condition: numeric_state
      entity: sensor.espscd40_co2_temperature
      above: 23
  card:
    type: entities
    entities:
      - entity: sensor.espscd40_co2_temperature
    card_mod:
      style: |
        ha-card {
           --ha-card-background:
          {% if states('sensor.espscd40_co2_temperature') | int > 18 %}
           #ff4500;
          {% elif states('sensor.espscd40_co2_temperature') | int > 23 %}
           #ff4500;
          {% elif states('sensor.espscd40_co2_temperature') | int > 24 %}
           #ffd700;
          {% else %}
           #008000;
          {% endif %}
          --paper-item-icon-color:black;
          color: black;
          font-size: 25px;
          font-weight: bold;
         }
- type: conditional
  conditions:
    - condition: state
      entity: input_boolean.frontdoor_detection_mode
      state: "on"
  card:
    type: custom:webrtc-camera
    url: rtsp://username:password@192.168.1.174:554//h264Preview_01_main

{% endraw %}
```

#### Temperature too high

The entity used here is based on the [KNMI weather alarm scraper](/homeassistant/homeassistant_dashboard_weather_nl#weather-alarm).

```yaml
{% raw %}
# Source code by vdbrink.github.io

{% endraw %}
```

#### Camera stream

<a href="images_layout_stretch/camera_stream.png">
<img src="images_layout_stretch/camera_stream.png" alt="camera stream" width="450px" />
</a>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Dashboard conditional card code for the camera stream
type: conditional
conditions:
  - condition: state
    entity: input_boolean.frontdoor_detection
    state: "on"
card:
  type: custom:webrtc-camera
  url: rtsp://username:password@192.168.1.111:554//h264Preview_01_main

{% endraw %}
```

---
### Gauge

Two Gauge elements next to each other with the current room- and outside temperatures.

When you place them in a horizontal stack, they are shown smaller.

<a href="images_layout_stretch/2gauges.png">
<img src="images_layout_stretch/2gauges.png" alt="2 gauges" width="450px" />
</a>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Dashboard gauge card code
type: vertical-stack
cards:
  - type: horizontal-stack
    cards:
      - type: gauge
        severity:
          green: 21
          yellow: 23
          red: 25
        entity: sensor.espscd40_co2_temperature
        max: 27
        min: 19
        needle: true
        name: office temperatuur
      - type: gauge
        severity:
          green: 21
          yellow: 23
          red: 25
        entity: sensor.tempest_st_temperature
        max: 26
        min: 20
        needle: true
        name: buiten temperatuur
{% endraw %}
```

### Flexible Horseshoe card

This card needs extended settings.

See the repo page [https://github.com/AmoebeLabs/flex-horseshoe-card](https://github.com/AmoebeLabs/flex-horseshoe-card?tab=readme-ov-file#a-basic-example) for all possible details.

---
## Related articles

<div class="hp-tiles hp-options">
<a class="hp-card hp-tile" href="/projects/stretch_display">
<img src="/projects/images_stretch_display/office_display_next2monitor.jpg" alt="Stretch display next to a monitor" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Project</span><strong>Stretch display</strong><p>The hardware I use for this display and how I set it up.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_examples_overview">
<img src="/homeassistant/images_layout/ha_layout_banner.png" alt="Visual overview of dashboard cards" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Visual overview of dashboard cards</strong><p>Other examples of dashboard elements, from weather and pollen to date and time.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_tablet_in_kiosk_mode">
<img src="/homeassistant/images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png" alt="Home Assistant dashboard on a tablet in kiosk mode" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Tablet in kiosk mode</strong><p>How to set up kiosk mode to show your dashboard fullscreen on a tablet.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/">
<img src="/homeassistant/images/ha_banner.png" alt="Home Assistant dashboard examples" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard examples</strong><p>All my other Home Assistant dashboard examples.</p></div>
</a>
</div>
