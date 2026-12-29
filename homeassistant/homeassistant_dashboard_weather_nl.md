---
title: "Buienradar in Home Assistant: Dutch weather dashboard"
description: "Dutch weather on your Home Assistant dashboard: rain radar, Buienradar, Weeronline, expected rain and weather alarms."
category: Home Assistant
tags: [HACS, Home Assistant, weather, dashboard, Dutch, rain, HA Marketplace]
image: /homeassistant/images/rain_radar_animated.png
permalink: /homeassistant/homeassistant_dashboard_weather_nl
last_modified_at: 2026-12-29
---
# Home Assistant dashboard: Weather in The Netherlands


<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;" alt="Home Assistant logo" height="100px"></a>

Here you can find dashboards related to the weather in the Netherlands.

There are a lot of weather sites that provide weather data on the web or in apps.
We can also use that data to show directly on our Home Assistant dashboards.

<a href="/homeassistant/"><img src="images_weather/overview_weather_elements.png" alt="weather elements" height="1200px"></a>

---
## Table of Contents
<!-- TOC -->
  * [Neerslag App](#neerslag-app)
  * [Rain expected value](#rain-expected-value)
  * [Rain radar animated](#rain-radar-animated)
    * [Buienradar with residence marker](#buienradar-with-residence-marker)
    * [Weeronline](#weeronline)
      * [3 days weather predictions](#3-days-weather-predictions)
      * [Rain Radar](#rain-radar)
  * [Weather alarm map](#weather-alarm-map)
  * [Weather alarm](#weather-alarm)
    * [Weather alarm with colored icon](#weather-alarm-with-colored-icon)
    * [Conditional weather alarm 1](#conditional-weather-alarm-1)
    * [Conditional weather alarm 2](#conditional-weather-alarm-2)
  * [Pollen](#pollen)
    * [image](#image)
    * [Kleenex pollen radar Integration](#kleenex-pollen-radar-integration)
  * [Precipitation surplus (neerslagoverschot)](#precipitation-surplus-neerslagoverschot)
  * [Bike/BBQ/Terrace weather score upcoming days](#bikebbqterrace-weather-score-upcoming-days)
  * [Animated weather predictions](#animated-weather-predictions)
  * [Weather predictions](#weather-predictions)
    * [Example 1](#example-1)
    * [Example 2](#example-2)
<!-- TOC -->

---
## Neerslag App

Show expected rain from the possible Dutch sources Buienalarm and Buienradar.

![Neerslag App](https://github.com/aex351/home-assistant-neerslag-app/raw/main/documentation/example.png)

Repo: [https://github.com/aex351/home-assistant-neerslag-app](https://github.com/aex351/home-assistant-neerslag-app)

Install this integration via this button in your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aex351&repository=home-assistant-neerslag-app&category=integration)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Rain forecast card with the Buienalarm and Buienradar
# Dashboard card code
type: custom:neerslag-card
title: Neerslag
entities:
- sensor.neerslag_buienalarm_regen_data
- sensor.neerslag_buienradar_regen_data
{% endraw %}
```

<!--
Based on the Buienalarm data, I created [multiple sensors](/homeassistant/homeassistant_templates#rain-conditions)
to indicate when:
* [It starts with light/medium/heavy rain](/homeassistant/homeassistant_templates#time-when-heavy-rain-is-expected)
* [At what time it will be dry again](/homeassistant/homeassistant_templates#time-when-it-becomes-dry-again)
* [Expected rain amount](/homeassistant/homeassistant_templates#expected-rain-amount)

Take also a look at these templates.
-->

---
## Rain expected value

Based on the Buienalarm data: a number showing how much rain is expected.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor with the total amount of rain expected
# Dashboard card code
template:
  - sensor:
      - name: "Buienalarm rain expected"
        unique_id: buienalarm_rain_expected
        state: >-
          {% set rain = state_attr('sensor.neerslag_buienalarm_regen_data', 'data').precip %}
          {% set total_precip = 0 %}
          {% for value in rain %}
            {% set total_precip = total_precip + (value | int) %}
          {% endfor %}
          {{ total_precip }}
{% endraw %}
```

---

## Rain radar animated

### Buienradar with residence marker

Buienradar has a Home Assistant [integration](https://www.home-assistant.io/integrations/buienradar/) which contains, next to weather entities, also an animation of the expected rain for the Netherlands.

*I added an extra residence marker to it myself!*

#### Result

<img src="images_weather/buienradar.gif" alt="Rain radar animated with buienradar" width="400px">

#### Installation

You need to install the `Buienradar` integration with this button
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=buienradar)

#### Enable the radar entity

Enable the Buienradar radar entity `camera.buienradar`; this one is disabled by default.

See how to do this:

<img src="images_weather/buienradar_camera_activate.gif" alt="Enable camera.buienradar entity" width="400px">

Or go directly to all entities [![Open your Home Assistant instance and show the entities.](https://my.home-assistant.io/badges/entities.svg)](https://my.home-assistant.io/redirect/entities) and filter by `camera.buienradar`.

#### Create the dashboard card

Now all preparations are done. The dashboard card can be created.

Add a new card to your dashboard (or edit your existing one) with this content
and change the `top` and `left` properties to position the marker to your residence.
And use `scale` to change the size of the image.

The marker looks like this: ![marker_home.svg](images_weather/marker_home.svg)\
You can also use any other images you like better.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements card with the live Buienradar image
# Dashboard card code
type: picture-elements
camera_image: camera.buienradar
camera_view: live
aspect_ratio: '1:0.75'
elements:
  - type: image
    image: https://vdbrink.github.io/homeassistant/images_weather/marker_home.svg
    style:
      top: 60%
      left: 50%
      scale: 100%
{% endraw %}
```

(The `aspect_ratio` is needed because by default only half of the image is shown.)

#### Alternative implementation

Instead of an online file, it's also possible to use a camera entity or download the file locally.

<details markdown="1">
  <summary><b>> Click here to see the other examples with: camera entity / local file >></b></summary>

##### Via a camera image

Add a Generic camera integration:

[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=generic)

Use the URL [https://raw.githubusercontent.com/vdbrink/vdbrink.github.io/main/homeassistant/images_weather/marker_home.svg](https://raw.githubusercontent.com/vdbrink/vdbrink.github.io/main/homeassistant/images_weather/marker_home.svg)
It's this marker
![marker_home.svg](images_weather/marker_home.svg)

Rename the sensor to `camera.marker_home`

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements card with the live Buienradar image
# Dashboard card code
type: picture-elements
camera_image: camera.buienradar
camera_view: live
aspect_ratio: '1:0.75'
elements:
  - type: image
    entity: camera.marker_home
    camera_image: camera.marker_home
    style:
      top: 60%
      left: 50%
      scale: 100%
{% endraw %}
```

##### Via a local image

You can also use the image as a local image.\
Download the file [https://raw.githubusercontent.com/vdbrink/vdbrink.github.io/main/homeassistant/images_weather/marker_home.svg](https://raw.githubusercontent.com/vdbrink/vdbrink.github.io/main/homeassistant/images_weather/marker_home.svg)
and place it in your local Home Assistant `/www/` directory.\
And use this script:

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements card with the live Buienradar image
# Dashboard card code
type: picture-elements
camera_image: camera.buienradar
camera_view: live
aspect_ratio: '1:0.75'
elements:
  - type: image
    image: /local/marker_home.svg
    style:
      top: 60%
      left: 50%
      scale: 100%
{% endraw %}
```
</details>

---

### Weeronline

Via the link [https://www.weeronline.nl/widgets](https://www.weeronline.nl/widgets) you can select multiple widgets and the corresponding city.
These widgets can be included via an iframe on your dashboard.

#### 3 days weather predictions

Three-day weather predictions.

<img src="images_weather/weeronline_3days.png" alt="Weeronline 3 days weather" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Iframe card with a three-day weather prediction widget
# Dashboard card code
type: iframe
url: https://www.weeronline.nl/widget/weather?id=4058458
aspect_ratio: "1.7"
{% endraw %}
```

#### Rain Radar

An animated image of a 2-hour rain prediction in steps of 5 minutes.

<img src="images_weather/rain_radar_animated.png" alt="Rain radar animated" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Iframe card with the animated rain radar from Weeronline
# Dashboard card code
type: iframe
url: https://www.weeronline.nl/widget/radar?id=135
aspect_ratio: '1.06'
{% endraw %}
```

---

## Weather alarm map

Source: KNMI

Alarm code colors per province.

<img src="images_weather/weather_alarm_map_knmi.jpg" alt="Weather alarm map" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements card with the KNMI weather alarm map
# Dashboard card code
type: picture-elements
image: https://cdn.knmi.nl/knmi/map/current/weather/warning/waarschuwing_land_0_new.gif
elements:
- type: image
  title: Weercode
  tap_action:
  action: url
  url_path: https://knmi.nl
{% endraw %}
```
---

## Weather alarm

Source: KNMI

Show the weather alarm code and description from the [KNMI.nl site](https://www.knmi.nl/nederland-nu/weer/waarschuwingen/) directly on your dashboard like this:

<img src="images_weather/weather_alarm_knmi.png" alt="Weather alarm" width="400px">

First, you need to define a scraper to scrape the latest alarm code and description every 10 minutes.

You can accomplish this by adding the YAML to the `configuration.yaml` file or by configuring it via the Home Assistant frontend **Scrape** integration.\
I also have a [dedicated page](homeassistant_web_scraper) about this integration, how it can be used to integrate almost any website data directly into your dashboard.\
Install this integration via this button in your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=scrape)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Scrape sensors which read the KNMI weather alarm code
# configuration.yaml
- platform: scrape
  resource: https://www.knmi.nl/nederland-nu/weer/waarschuwingen/overijssel
  select: "div.alert__heading"
  name: "knmi weercode"
  scan_interval: 600

- platform: scrape
  resource: https://www.knmi.nl/nederland-nu/weer/waarschuwingen/overijssel
  select: "a.alert__description"
  name: "knmi weer waarschuwing"
  scan_interval: 600
{% endraw %}
```

### Weather alarm with colored icon

Weather alarm block with a colored icon in the color of the alarm.

<img src="images_weather/weather_alarm_text_color.png" alt="Weather alarm text with icon colored" width="400px">

The custom CSS color styling is done with the HACS module [lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod).\
Install this integration via this button in your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-card-mod&category=integration)

Corresponding YAML code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Entities card with the KNMI weather alarm sensors
# Dashboard card code
type: entities
title: Weer alarm
entities:
    - entity: sensor.knmi_weercode
      name: KNMI Weercode
      icon: mdi:bell-ring
      card_mod:
        style: |
          :host {
              --card-mod-icon-color:
              {% if is_state('sensor.knmi_weercode', 'Code groen') %}
                #008000;
              {% elif is_state('sensor.knmi_weercode', 'Code geel') %}
                #ffd700;
              {% elif is_state('sensor.knmi_weercode', 'Code oranje') %}
                #ffa500;
              {% elif is_state('sensor.knmi_weercode', 'Code rood') %}
                #CC0000;
              {% else %}
                #44739e
              {% endif %}
          }
    - entity: sensor.knmi_weer_waarschuwing
      icon: mdi:alarm-light
show_header_toggle: true
state_color: true
{% endraw %}
```

Check the [styling](homeassistant_dashboard_styling) page for more ways to give elements the color of the weather alarm.

### Conditional weather alarm 1

You can also add this data to a section on your dashboard with `Important data` and only show this information when it's not code green.
The text is also clickable to open the corresponding site with more details.

<img src="images_weather/weather_alarm_text.png" alt="Weather alarm text" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Conditional entities card when there is a weather alarm
# Dashboard card code
- type: entities
  entities:
    - type: conditional
      conditions:
        - entity: sensor.knmi_weercode
          state_not: Code groen
      row:
        entity: sensor.knmi_weercode
        tap_action:
          action: url
          url_path: >-
            https://www.knmi.nl/nederland-nu/weer/waarschuwingen/overijssel
    - type: conditional
      conditions:
        - entity: sensor.knmi_weercode
          state_not: Code groen
      row:
        entity: sensor.knmi_weer_waarschuwing
        tap_action:
          action: url
          url_path: >-
            https://www.knmi.nl/nederland-nu/weer/waarschuwingen/overijssel
{% endraw %}
```

---
### Conditional weather alarm 2

This is another presentation, based on the [KNMI weather alarm website data](#weather-alarm).
It shows the weather alarm text in a large size with the background card color the same as the weather alarm level, green, yellow, orange or red.

For this card I used the extra Marketplace (HACS) integrations [Mushroom card](/homeassistant/homeassistant_dashboard_card_mushroom) and [card_mod](/homeassistant/homeassistant_dashboard_hacs#card-mod-3-lovelace-card-mod) to add the custom color styling.

This YAML code shows the card only when the weather code is not code green (unavailable).
To show the alarm also when there is no alarm, just remove the `type: conditional` block and only use the YAML code starting from `type: custom:mushroom-title-card`.

<img src="images_weather/weather_alarm_knmi_colored_background.png" alt="optional Weather alarm" width="400px">

This is the corresponding code with a bigger font size:
```yaml
{% raw %}
type: conditional
conditions:
  - entity: sensor.knmi_weercode
    state_not: unavailable
card:
  type: custom:mushroom-title-card
  title: |
    {{ states('sensor.knmi_weer_waarschuwing') | replace('.', '.\n') }}
  card_mod:
    style: |
      ha-card {
        background:
        {% if is_state('sensor.knmi_weercode', 'Code groen') %}
         #008000 !important;
        {% elif is_state('sensor.knmi_weercode', 'Code rood') %}
         #CC0000 !important;
        {% elif is_state('sensor.knmi_weercode', 'Code geel') %}
         #ffd700 !important;
        {% elif is_state('sensor.knmi_weercode', 'Code oranje') %}
         #ff6f00 !important;
        {% else %}
         #44739e !important;
        {% endif %}
        --title-color: #000 !important;
        padding-top: 10px !important;
        h1 {
           font-size: 45px !important;
           line-height: 45px !important;
           font-weight: bold !important;
        }
       }
{% endraw %}
```

---
## Pollen

### image
Source: Pollennieuws

Show the current pollen intensity image.

<img src="images_weather/pollennieuws.png" alt="Pollennieuws" width="400px">

This is the basic variant that shows only the image.
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture card with the pollen map of the Netherlands from Pollennieuws
# Dashboard card code
type: picture-elements
image: https://pollennieuws.nl/weerkaart/KaartNL_280-website.png
{% endraw %}
```

In this version, it's possible to also click on the image to open the Pollennieuws website.

You have to place the [overlay image black.png](images/black.png) in the Home Assistant `www` directory first.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements card with the pollen map
# Dashboard card code
type: picture-elements
image: https://pollennieuws.nl/weerkaart/KaartNL_280-website.png
elements:
- type: image
  title: Pollennieuws
  tap_action:
    action: url
    url_path: https://pollennieuws.nl
  image: /local/black.png
  aspect_ratio: 1x1
  style:
    top: 0%
    left: 0%
    height: 200%
    width: 228%
    opacity: 0%
{% endraw %}
```

---

### Kleenex pollen radar Integration

<img src="images_kleenex/kleenex_colored_presentation.png" alt="Kleenex pollen radar in colors" width="400px">

Check out my [dedicated page](homeassistant_hacs_kleenex) about this integration.

---

## Precipitation surplus (neerslagoverschot)

Source: KNMI

Image with the precipitation surplus (neerslagoverschot) for (the last) 3 months.

<img src="images_weather/weather_neerslagoverschot.png" alt="Precipitation surplus (neerslagoverschot)" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements card with the KNMI map of the precipitation surplus
# Dashboard card code
type: picture-elements
image: >-
  https://cdn.knmi.nl/knmi/map/page/klimatologie/geografische-overzichten/rdev/rdev_geografisch.png
elements:
  - type: image
    title: Neerslagoverschot
{% endraw %}
```

---

## Bike/BBQ/Terrace weather score upcoming days

Source: Weerplaza

An iframe with a compact presentation of the weather for the next 3 or 5 days and a score for different types of activities.

<img src="images_weather/weather_score_weerplaza.png" alt="Weather score" width="400px">

Find more widgets at [https://www.weerplaza.nl/weerwidgets/](https://www.weerplaza.nl/weerwidgets/)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Iframe card with a cycling weather widget from Weerplaza
# Dashboard card code
type: iframe
url: https://www.weerplaza.nl/weerwidgets/activiteit/?YT1maWV0cyZnaWQ9NTU3NQ==
aspect_ratio: 60%
title: fietsweer
{% endraw %}
```


---
## Animated weather predictions

<img src="images_hacs/hacs_clock-weather-card.png" alt="Animated weather predictions with clock-weather-card" width="400px">

Install the HACS [**clock-weather-card**](https://github.com/pkissling/clock-weather-card#readme) integration via this button
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=pkissling&repository=clock-weather-card&category=integration)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Clock Weather Card with a 3-day forecast in Dutch
# Dashboard card code
type: custom:clock-weather-card
entity: weather.home
forecast_days: 3
locale: nl
time_format: 24
date_pattern: P
hide_today_section: false
hide_forecast_section: false
{% endraw %}
```

This card is highly customizable.
To show more days, no clock and also the expected weather per hour.

<img src="images_weather/weather_per_hour.jpg" alt="clock-weather-card per hour" width="400px">

This is the corresponding code:

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Clock Weather Card as 5-day forecast only
# Dashboard card code
type: custom:clock-weather-card
entity: weather.forecast_home
forecast_days: 5
locale: nl
time_format: 24
hide_clock: true
date_pattern: ""
hide_today_section: true
hide_forecast_section: false
hourly_forecast: true
forecast_rows: 12
{% endraw %}
```

---
## Weather predictions

Nice overview of the current weather predictions.

Install the HACS [**weather-chart-card**](https://github.com/mlamberts78/weather-chart-card?tab=readme-ov-file#weather-chart-card) integration via this button
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=mlamberts78&repository=weather-chart-card&category=integration)

### Example 1

With current weather conditions.

<img src="images_hacs/hacs_weather-chart-card.png" alt="Weather predictions with weather-chart-card" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Weather Chart Card with the current weather conditions
# Dashboard card code
type: custom:weather-chart-card
entity: weather.home
{% endraw %}
```

### Example 2

Only with forecast data and alternative style 2.

<img src="images_hacs/hacs_weather-chart-card2.png" alt="Weather predictions with weather-chart-card, forecast only" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Weather Chart Card with only the forecast in style 2
# Dashboard card code
type: custom:weather-chart-card
entity: weather.forecast_home
forecast:
  style: style2
  round_temp: true
  condition_icons: false
  show_wind_forecast: false
show_main: false
show_attributes: false
{% endraw %}
```

---
## Related articles

<div class="hp-tiles hp-options">
<a class="hp-card hp-tile" href="/homeassistant/">
<img src="/homeassistant/images/home_assistant_logo.png" alt="Home Assistant logo" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant tips and tricks</strong><p>All my other Home Assistant pages, such as dashboard examples with copy-paste code.</p></div>
</a>
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_weather_station">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90 weather station</strong><p>This Zigbee 7-in-1 weather station is a solar powered weather station which measures temperature, humidity, wind, rain, light, UV and air pressure.</p></div>
</a>
</div>
