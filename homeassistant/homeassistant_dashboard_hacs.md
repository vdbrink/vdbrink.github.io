---
title: "Home Assistant dashboard: Awesome Marketplace custom elements"
description: "Awesome Marketplace (HACS) custom cards for your Home Assistant dashboard, with install buttons and YAML examples for extra features that are not available by default."
category: Home Assistant
tags: [HACS, Home Assistant, dashboard, Mushroom, auto-entities, templates, HA Marketplace]
image: /homeassistant/images/home_assistant_logo.png
permalink: /homeassistant/homeassistant_dashboard_hacs
last_modified_at: 2026-12-29
---
# Home Assistant dashboard: Awesome Marketplace custom elements

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;" alt="Home Assistant logo" height="100px"></a>

Here you find Home Assistant (Lovelace) dashboard custom elements that are not available by default, 
but that you can add nice extra features to your dashboard.
<br><br>

---

## Table of Contents
<!-- TOC -->
  * [auto-entities](#auto-entities)
  * [Mushroom](#mushroom)
  * [card-mod 3 (lovelace-card-mod)](#card-mod-3-lovelace-card-mod)
  * [slider-entity-row](#slider-entity-row)
  * [multiple-entity-row](#multiple-entity-row)
  * [template-entity-row](#template-entity-row)
  * [Swipe Navigation](#swipe-navigation)
  * [Atomic Calendar Revive](#atomic-calendar-revive)
  * [Birthday Reminder Card](#birthday-reminder-card)
  * [Clock Weather Card](#clock-weather-card)
  * [Lovelace animated weather card](#lovelace-animated-weather-card)
  * [Neerslag App](#neerslag-app)
<!-- TOC -->

---

## auto-entities

Dynamically show entities based on a variety of sorting and filtering options.

Example: Show all temperature entities, sorted by temperature, rounded to no decimals and colored based on the temperature.

<a href="images_autoentities/temp_round_sorted_color-autoentities.png">
<img src="images_autoentities/temp_round_sorted_color-autoentities.png" alt="Temperatures rounded, sorted and colored" width="400px">
</a>
<em style="display:block; text-align:center">auto-entities example: temperatures rounded, sorted and colored</em>

Repo: [https://github.com/thomasloven/lovelace-auto-entities](https://github.com/thomasloven/lovelace-auto-entities)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-auto-entities&category=integration)

I have a [dedicated auto-entities examples page](homeassistant_dashboard_card_auto-entities) with these examples:
* [Temperatures (rounded, sorted and colored)](homeassistant_dashboard_card_auto-entities#temperatures-rounded-sorted-and-colored)
* [Humidity (rounded, sorted and colored)](homeassistant_dashboard_card_auto-entities#humidity-rounded-sorted-and-colored)
* [Show lights ordered by state](homeassistant_dashboard_card_auto-entities#show-lights-ordered-by-state)
* [Show only the lights which are 'on'](homeassistant_dashboard_card_auto-entities#show-only-the-lights-which-are-on)
* [Latest activities (motions and doors)](homeassistant_dashboard_card_auto-entities#latest-activities-motions-and-doors)
* [Open windows](homeassistant_dashboard_card_auto-entities#open-windows)
* [Missing devices](homeassistant_dashboard_card_auto-entities#missing-devices)
* [Full moon (single condition)](homeassistant_dashboard_card_auto-entities#full-moon-single-condition)
* [Only X days left (multiple conditions with AND)](homeassistant_dashboard_card_auto-entities#only-x-days-left-multiple-conditions-with-and)
* [Upcoming week and sort by days](homeassistant_dashboard_card_auto-entities#upcoming-week-and-sort-by-days)
* [With attribute data](homeassistant_dashboard_card_auto-entities#with-attribute-data)
* [Conditional mushroom cards](homeassistant_dashboard_card_auto-entities#conditional-mushroom-cards)

I also have a dashboard with [chores](homeassistant_dashboard_chores) based on this custom element.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# All temperature sensors, sorted from high to low and rounded to whole degrees.
# Dashboard card code
type: custom:auto-entities
card:
  type: entities
  show_header_toggle: false
  state_color: false
  title: Temperature
filter:
  include:
    - entity_id: sensor.temp*.temperature
      options:
        type: custom:template-entity-row
        state: |
          {{ states(config.entity)|round(0)}} °C
        style: |
          :host {
            --paper-item-icon-color:
             {% set level = states(config.entity)|round(0) %}
             {% if level >= 26 %} firebrick
             {% elif level >= 25 %} orange
             {% elif level < 10 %} blue
             {% else %} var(--primary-text-color)
             {% endif %}
             ;
           }
show_empty: false
sort:
  method: state
  reverse: true
  numeric: true
{% endraw %}
```

---

## Mushroom

With the Mushroom element, you can add small elements on top of your dashboard.\
It can be only a colored icon, or also show a state value.\
You can also show them only for a specific state.
For example: rain expected, a CO2 level that is too high, a wrong temperature, or nice weather to sit outside.

Examples:

<div style="display:flex; justify-content:center; gap:10px; flex-wrap:wrap;">
<div>
<a href="images_mushroom/mushroom_examples.png">
<img src="images_mushroom/mushroom_examples.png" width="350px" alt="Mushroom examples"/>
</a>
<em style="display:block; text-align:center">Mushroom examples</em>
</div>
<div>
<a href="images_mushroom/mushroom_co2.png">
<img src="images_mushroom/mushroom_co2.png" height="50px" alt="Mushroom CO2 indicator"/>
</a>
<em style="display:block; text-align:center">Mushroom CO2 indicator</em>
</div>
<div>
<a href="images_mushroom/mushroom_home.png">
<img src="images_mushroom/mushroom_home.png" height="50px" alt="Mushroom home indicator"/>
</a>
<em style="display:block; text-align:center">Mushroom home indicator</em>
</div>
</div>

Repo: [https://github.com/piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=piitaya&repository=lovelace-mushroom&category=integration)


[My dedicated page about the Mushroom element >>](homeassistant_dashboard_card_mushroom)

---

## card-mod 3 (lovelace-card-mod)

Add custom CSS styling to your dashboard.

Example: Colored icon based on entity state.

<a href="images_styling/colored_icon.png">
<img src="images_styling/colored_icon.png" alt="Colored icon" width="350px">
</a>
<em style="display:block; text-align:center">colored icon based on the entity state</em>

I have a [styling page](homeassistant_dashboard_styling) with multiple examples based on this custom element.

Repo: [https://github.com/thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-card-mod&category=integration)

The entity used here is based on the [KNMI weather alarm scraper](/homeassistant/homeassistant_dashboard_weather_nl#weather-alarm).

```yaml
{% raw %}
# Source code by vdbrink.github.io
# KNMI weather alarm sensor, colored by alarm level.
# Dashboard card code
type: entities
entities:
  - entity: sensor.knmi_weercode
    tap_action:
      action: url
      url_path: https://www.knmi.nl/nederland-nu/weer/waarschuwingen/
    card_mod:
      style: |
        :host {
          --card-mod-icon-color:
          {% if is_state('sensor.knmi_weercode', 'Code groen') %}
           #008000;
          {% elif is_state('sensor.knmi_weercode', 'Code rood') %}
           #CC0000;
          {% elif is_state('sensor.knmi_weercode', 'Code geel') %}
           #ffd700;
          {% elif is_state('sensor.knmi_weercode', 'Code oranje') %}
           #ffa500;
          {% else %}
           #44739e
          {% endif %}
         }
{% endraw %}
```

---

## slider-entity-row

Add a slider for brightness, volume, cover position, speed, number, etc.

<a href="images_hacs/hacs_slider-entity-row.png">
<img src="images_hacs/hacs_slider-entity-row.png" alt="slider-entity-row" width="400px">
</a>
<em style="display:block; text-align:center">slider-entity-row example</em>

Repo: [https://github.com/thomasloven/lovelace-slider-entity-row](https://github.com/thomasloven/lovelace-slider-entity-row)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-slider-entity-row&category=integration)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Light entity row with a toggle switch, using the slider-entity-row custom element.
# Dashboard card code
type: custom:slider-entity-row
entity: light.group_light1
toggle: true
{% endraw %}
```

---

## multiple-entity-row

Place multiple entities compactly on a single row.

![multiple-entity-row](https://raw.githubusercontent.com/benct/lovelace-multiple-entity-row/master/example.png)

Repo: [https://github.com/benct/lovelace-multiple-entity-row](https://github.com/benct/lovelace-multiple-entity-row)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=benct&repository=lovelace-multiple-entity-row&category=integration)

---

## template-entity-row

Customize a single row for multiple entities.

In this example, a rounded temperature is shown with an icon that is colored based on the temperature.

<a href="images_hacs/hacs_template-entity-row.png">
<img src="images_hacs/hacs_template-entity-row.png" alt="template-entity-row" width="400px">
</a>
<em style="display:block; text-align:center">template-entity-row example: rounded temperature with a colored icon</em>

Repo: [https://github.com/thomasloven/lovelace-template-entity-row](https://github.com/thomasloven/lovelace-template-entity-row)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-template-entity-row&category=integration)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Shows the rounded temperature with an icon color.
# Dashboard card code
type: entities
entities:
  - entity: sensor.temp1_temperature
    type: custom:template-entity-row
    state: |
      {{ states(config.entity)|round(0)}} °C
    style: |
      :host {
        --paper-item-icon-color:
         {% set level = states(config.entity)|round(0) %}
         {% if level >= 30 %} firebrick
         {% elif level >= 25 %} orange
         {% elif level < 10 %} blue
         {% else %} var(--primary-text-color)
         {% endif %}
         ;
       }
       .state {
         color:
         {% set level = states(config.entity)|round(0) %}
         {% if level >= 30 %} firebrick
         {% elif level >= 25 %} orange
         {% elif level < 10 %} blue
         {% else %} var(--primary-text-color)
         {% endif %}
       }
{% endraw %}
```

---

## Swipe Navigation

Swipe left or right to switch to the side Lovelace dashboard on your mobile device.

Repo: [https://github.com/zanna-37/hass-swipe-navigation](https://github.com/zanna-37/hass-swipe-navigation)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=zanna-37&repository=hass-swipe-navigation&category=integration)

---

## Atomic Calendar Revive

A Google calendar overview.

<a href="images_hacs/hacs_atomic-calendar-revive.png">
<img src="images_hacs/hacs_atomic-calendar-revive.png" alt="Atomic Calendar Revive" width="400px">
</a>
<em style="display:block; text-align:center">Atomic Calendar Revive overview</em>

Repo: [https://github.com/totaldebug/atomic-calendar-revive#about-the-project](https://github.com/totaldebug/atomic-calendar-revive#about-the-project)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=totaldebug&repository=atomic-calendar-revive&category=integration)

---

## Birthday Reminder Card

A birthday and wedding day overview.

<a href="https://github.com/erlsta/homeassistant-lovelace-birthday-reminder-card/raw/master/birthday-card.png">
<img src="https://github.com/erlsta/homeassistant-lovelace-birthday-reminder-card/raw/master/birthday-card.png" alt="birthday-reminder-card" width="400px">
</a>
<em style="display:block; text-align:center">Birthday Reminder Card</em>

Repo: [https://github.com/erlsta/homeassistant-lovelace-birthday-reminder-card](https://github.com/erlsta/homeassistant-lovelace-birthday-reminder-card)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=vdbrink&repository=homeassistant-lovelace-birthday-reminder-card&category=plugin)

To add your own dates, edit the `birthday-reminder-card.js` file.
You can find it in the `www` folder of your Home Assistant installation.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Shows the birthdays of the next 30 days.
# Dashboard card code
type: custom:birthday-card
title: "Birthdays"
numberofdays: 30
{% endraw %}
```

---

## Clock Weather Card

A clock and weather forecast in one card.

<a href="images_hacs/clock-weather-card.gif">
<img src="images_hacs/clock-weather-card.gif" alt="Clock Weather Card" width="400px">
</a>
<em style="display:block; text-align:center">Clock Weather Card</em>

Repo: [https://github.com/pkissling/clock-weather-card](https://github.com/pkissling/clock-weather-card)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=pkissling&repository=clock-weather-card&category=integration)

You can also minimize the card so it only shows the weather forecast.
<a href="images_hacs/my_clock_weather_card.png">
<img src="images_hacs/my_clock_weather_card.png" alt="My Clock Weather Card" width="400px">
</a>
<em style="display:block; text-align:center">Clock Weather Card minimized to the weather forecast</em>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Clock Weather Card as weather forecast only for the next 5 days.
# Dashboard card code
type: custom:clock-weather-card
entity: weather.forecast_home
forecast_days: 5
locale: nl
time_format: 24
hide_clock: true
date_pattern: ''
hide_today_section: true
hide_forecast_section: false
{% endraw %}
```

[See also another presentation with the weather per hour >](/homeassistant/homeassistant_dashboard_weather#hourly-weather-card)

BeardedTinker made a YouTube video about this card.
[![Clock Weather Card HA installation](https://img.youtube.com/vi/jHgnO3JryCM/0.jpg)](https://www.youtube.com/watch?v=jHgnO3JryCM "Clock Weather Card HA installation")

---

## Lovelace animated weather card

Current weather conditions and the predictions for the coming days.

<a href="https://raw.githubusercontent.com/bramkragten/custom-ui/master/weather-card/weather-card.gif">
<img src="https://raw.githubusercontent.com/bramkragten/custom-ui/master/weather-card/weather-card.gif" alt="Lovelace animated weather card" width="400px">
</a>
<em style="display:block; text-align:center">Lovelace animated weather card</em>

Repo: [https://github.com/bramkragten/weather-card](https://github.com/bramkragten/weather-card)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=bramkragten&repository=weather-card&category=integration)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Weather Card with current weather and a 5-forecast overview for your weather entity.
# Dashboard card code
type: custom:weather-card
entity: weather.yourweatherentity
current: true
details: false
forecast: true
hourly_forecast: false
number_of_forecasts: 5
{% endraw %}
```

---

## Neerslag App

Show expected rain from the Dutch sources Buienalarm and Buienradar.

<a href="https://github.com/aex351/home-assistant-neerslag-app/raw/main/documentation/example.png">
<img src="https://github.com/aex351/home-assistant-neerslag-app/raw/main/documentation/example.png" alt="Neerslag App" width="400px">
</a>
<em style="display:block; text-align:center">Neerslag App</em>

Repo: [https://github.com/aex351/home-assistant-neerslag-app](https://github.com/aex351/home-assistant-neerslag-app)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=aex351&repository=home-assistant-neerslag-app&category=integration)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Rain forecast card with the Buienalarm and Buienradar precipitation sensors.
# Dashboard card code
type: custom:neerslag-card
title: Neerslag
entities:
- sensor.neerslag_buienalarm_regen_data
- sensor.neerslag_buienradar_regen_data
{% endraw %}
```

---

## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/">
<img src="/homeassistant/images/ha_banner.png" alt="Home Assistant dashboards" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard examples</strong><p>See also my other Home Assistant tips and tricks.</p></div>
</a>
<a class="hp-card hp-tile" href="homeassistant_dashboard_card_auto-entities">
<img src="/homeassistant/images_autoentities/temp_round_sorted_color-autoentities.png" alt="Home Assistant dashboard custom element: Auto-entities" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Custom element</span><strong>Auto-entities</strong><p>Dynamically show entities based on sorting and filtering options.</p></div>
</a>
<a class="hp-card hp-tile" href="homeassistant_dashboard_card_mushroom">
<img src="/homeassistant/images_mushroom/mushroom_examples.png" alt="Home Assistant dashboard card: Mushroom" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard card</span><strong>Mushroom</strong><p>Add small elements on top of your dashboard.</p></div>
</a>
<a class="hp-card hp-tile" href="homeassistant_templates">
<img src="/homeassistant/images_templates/ha_templates_banner.png" alt="Home Assistant: Templates" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Templates</strong><p>Template examples and how to create, debug and use your own helper templates and sensors.</p></div>
</a>
</div>
