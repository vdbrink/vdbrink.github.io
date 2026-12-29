---
title: "Home Assistant - Afvalbeheer"
description: "Show your waste collection calendar in Home Assistant with the HACS Afvalbeheer integration: dashboard card examples for the Dutch and Belgian bin days."
category: Home Assistant
tags: [HACS, Home Assistant, bin day, auto-entities, Mushroom, dashboard, Dutch, HA Marketplace]
image: /homeassistant/images_afvalbeheer/pres_list_icon_date.png
permalink: /homeassistant/homeassistant_hacs_afvalbeheer
last_modified_at: 2026-12-29
---

# Home Assistant - Afvalbeheer

<img style="float: right;margin-left:20px" src="images_afvalbeheer/kliko.jpg" height="250px" alt="Kliko">

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;margin-left:15px" alt="Home Assistant logo" height="100px"></a>

Here you find Home Assistant (Lovelace) dashboard examples related to the custom Marketplace (HACS) integration **Afvalbeheer** which you can easily use on your own dashboards.

Afvalbeheer is a Dutch and Belgian integration that works for many waste collectors.
This integration adds sensors to Home Assistant to show when a specific trash bin a.k.a. "kliko" (or for people in the east of NL who call it "otto") gets picked up.

Check the git repository to find all the options and if you can use it in your city: [https://github.com/pippyn/Home-Assistant-Sensor-Afvalbeheer/](https://github.com/pippyn/Home-Assistant-Sensor-Afvalbeheer/)

> **_UPDATE 01-08-2025:_**  Since version 6.0.0 YAML configuration is deprecated.
> All new installations and configurations should use the Home Assistant UI (Config Flow).
> Existing YAML configurations will automatically be imported and should be removed manually from configuration.yaml after the migration.

> For myself: I had enabled the prefix, but it wasn't migrated correctly and I had to rename the new sensors from `sensor.papier` to `sensor.<prefix>_papier` manually.

---
## Table of Contents
<!-- TOC -->
  * [Introduction](#introduction)
  * [Installation](#installation)
    * [Afvalbeheer integration](#afvalbeheer-integration)
    * [Auto-entities integration](#auto-entities-integration)
  * [HA presentations](#ha-presentations)
    * [Default presentation](#default-presentation)
    * [Sort by date](#sort-by-date)
      * [As row - order by date](#as-row---order-by-date)
      * [As list](#as-list)
      * [As list - days countdown](#as-list---days-countdown)
      * [As 2x2 raster](#as-2x2-raster)
    * [Custom helper entities: days countdown](#custom-helper-entities-days-countdown)
    * [Sorted by new countdown entities](#sorted-by-new-countdown-entities)
      * [As row](#as-row)
      * [As list](#as-list-1)
    * [Show conditional, only for the next 5 days](#show-conditional-only-for-the-next-5-days)
    * [Show conditional, only for tomorrow](#show-conditional-only-for-tomorrow)
    * [Mushroom element](#mushroom-element)
  * [LED strip indicator](#led-strip-indicator)
<!-- TOC -->

---

## Introduction

I want to show the upcoming waste collection not with a date, like 15-04-2024, as state but with a number of days countdown.
Also, a presentation that shows only the ones that are relevant for the upcoming few days.\
This is not available by default, but I've made it the way I wanted it.

I also add some extra dashboard presentation examples.

With this data, I also automated an LED strip to indicate which bin has to be put outside the day before pickup.

<a href="../projects/bin_day_led_strip_reminder">
<img src="../projects/images_bin_day/bin_day_ledstrip_reminder_banner.png" alt="Bin day - LED strip reminder" height="150px">
</a>

Enjoy reading it, and hopefully you can use it for your own dashboard.

---

## Installation

### Afvalbeheer integration

The Marketplace (HACS) integration `afvalbeheer` is available for a lot of Dutch and Belgian cities to get the collection days.

[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=pippyn&repository=Home-Assistant-Sensor-Afvalbeheer&category=integration)

For versions before 6.0.0, after the installation you need to add and configure these settings in your `configuration.yaml`. Now via the UI.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Afvalbeheer settings
# configuration.yaml
afvalbeheer:
    wastecollector: XXX  # Check https://github.com/pippyn/Home-Assistant-Sensor-Afvalbeheer/?tab=readme-ov-file#wastecollector
    resources:
        - restafval
        - gft
        - papier
        - pmd
    postcode: 1234AB
    streetnumber: 1
    upcomingsensor: 0        # (optional)
    dateformat: '%d-%m-%Y'   # (optional)
    dateonly: 1              # (optional)
    name: ""                 # (optional)
    nameprefix: 1            # (optional)
    builtinicons: 0          # (optional)
    dutch: 1                 # (optional)
{% endraw %}
```

### Auto-entities integration

I used the Marketplace (HACS) integration [auto-entities](homeassistant_dashboard_card_auto-entities) here; it is very useful and makes it possible to show only the (countdown) entities and sort them by date.
Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-auto-entities&category=integration)


---
## HA presentations

### Default presentation

When the installation is complete, you get at least four entities which you can add to your dashboard.

This is the default presentation.

<img src="images_afvalbeheer/default.png" alt="default afvalbeheer presentation" width="400px">

The downside is that it isn't ordered by date, you get colored icons (distracting and not matching the other default icons),
and you don't see the number of days. Now you need to know the current date and calculate for yourself when it's the right date to put it on the street.
So there is work to do to make it more practical and a cleaner presentation.

This dashboard code belongs to the above presentation screenshot.
In my case my `wastecollector` is `cyclus`, which is why I have that name in my sensor name. Yours can be different.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Entities card with the waste sensors (PMD, restafval, papier and GFT)
# Dashboard Entities card code
type: entities
entities:
  - entity: sensor.cyclus_pmd
  - entity: sensor.cyclus_restafval
  - entity: sensor.cyclus_papier
  - entity: sensor.cyclus_gft
show_header_toggle: false
{% endraw %}
```

---
### Sort by date

Each entity comes with extra data which can be used to sort by date, for example.\
It has an attribute called `Days_until` which contains the numeric days to bin day.\
It can be used for sorting on date by using the custom HACS card [auto-entities](homeassistant_dashboard_card_auto-entities).

<img src="images_afvalbeheer/days_until_states.png" alt="days until attribute" width="250px">

#### As row - order by date

An example to show the entities sorted by date in a row.
In this example `dateonly: 0` which also adds the day. But when set to `dateonly: 1` you only see the date as state underneath the icon.

<img src="images_afvalbeheer/pres_row_own-icon.png" alt="afvalbeheer presentation as row" width="400px">

The corresponding code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities glance card with all Cyclus waste sensors
# Entities Card Configuration
type: custom:auto-entities
card:
  type: glance
  title: Afval kalender
  columns: 4
filter:
  include:
    - entity_id: sensor.cyclus_*
sort:
  method: attribute
  attribute: Days_until
  numeric: true
{% endraw %}
```

#### As list

Show the default entities as a list, without a header, ordered by date.

<img src="images_afvalbeheer/pres_list.png" alt="afvalbeheer presentation as list" width="400px">

The corresponding code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities entities card with all Cyclus waste sensors
# Entities Card Configuration
type: custom:auto-entities
card:
  type: entities
filter:
  include:
    - entity_id: sensor.cyclus_*
sort:
  method: attribute
  attribute: Days_until
  numeric: true
{% endraw %}
```

#### As list - days countdown

Show the default entities as a list, ordered by date and show the days until bin day.

Unfortunately: It's not possible to show an attribute value in combination with card type glance.\
I created new helper [countdown](#custom-helper-entities-days-countdown) entities which make this possible.

<img src="images_afvalbeheer/pres_list_icon_date.png" alt="afvalbeheer presentation as list with original icon and days countdown" width="400px">

The corresponding code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities card with all Cyclus waste sensors
# Entities Card Configuration
type: custom:auto-entities
card:
  type: entities
  title: 'Afval kalender'
filter:
  include:
    - entity_id: sensor.cyclus_*
      options:
        type: custom:template-entity-row
        state: >
          {{state_attr(config.entity,'Days_until')}} dagen
sort:
  method: attribute
  attribute: Days_until
  numeric: true
{% endraw %}
```

#### As 2x2 raster

Show the default entities in a 2x2 raster, ordered by date.

<img src="images_afvalbeheer/pres_raster_2x2.png" alt="afvalbeheer presentation as 2x2 raster" width="400px">

The corresponding code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities glance card with all Cyclus waste sensors
# Entities Card Configuration
type: custom:auto-entities
card:
  type: glance
  title: Afval kalender
  columns: 2
filter:
  include:
    - entity_id: sensor.cyclus_*
sort:
  method: attribute
  attribute: Days_until
  numeric: true
{% endraw %}
```

---
### Custom helper entities: days countdown

I wanted my presentation like this:
* Only with the number of days instead of the full date as the state value.
* A more subtle icon that matches the rest of the icons on my dashboard.
* Ordered by days left

<img src="images_afvalbeheer/days_countdown.png" alt="countdown" width="400px">

To get this done, I needed to create some new helper sensors with the countdown in days as state value.\
Add this to `configuration.yaml` (or add it to `template.yaml` without the first `template:` line.)

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor with the days until the next paper waste pickup
# configuration.yaml
template:
  - sensor:
      - name: "Paper waste pickup countdown"
        unique_id: paper_waste_pickup_countdown
        state: >-
          {% set datex = state_attr('sensor.cyclus_papier','Sort_date') | string %}
          {{ ((as_timestamp(strptime(datex, '%Y%m%d')) - as_timestamp(now())) / (60 * 60 * 24)) | round(0, 'ceil')  }}
        icon: mdi:delete-empty
        unit_of_measurement: "dagen"

      - name: "Gft waste pickup countdown"
        unique_id: gft_waste_pickup_countdown
        state: >-
          {% set datex = state_attr('sensor.cyclus_gft','Sort_date') | string %}
          {{ ((as_timestamp(strptime(datex, '%Y%m%d')) - as_timestamp(now())) / (60 * 60 * 24)) | round(0, 'ceil')  }}
        icon: mdi:delete-empty
        unit_of_measurement: "dagen"

      - name: "Rest waste pickup countdown"
        unique_id: rest_waste_pickup_countdown
        state: >-
          {% set datex = state_attr('sensor.cyclus_restafval','Sort_date') | string %}
          {{ ((as_timestamp(strptime(datex, '%Y%m%d')) - as_timestamp(now())) / (60 * 60 * 24)) | round(0, 'ceil')  }}
        icon: mdi:delete-empty
        unit_of_measurement: "dagen"

      - name: "Plastic waste pickup countdown"
        unique_id: plastic_waste_pickup_countdown
        state: >-
          {% set datex = state_attr('sensor.cyclus_pmd','Sort_date') | string %}
          {{ ((as_timestamp(strptime(datex, '%Y%m%d')) - as_timestamp(now())) / (60 * 60 * 24)) | round(0, 'ceil')  }}
        icon: mdi:delete-empty
        unit_of_measurement: "dagen"
{% endraw %}
```

---
### Sorted by new countdown entities

#### As row

Show the new countdown entities, with the countdown days, all with the same icon, ordered by date in a row.

<img src="images_afvalbeheer/pres_row_date.png" alt="afvalbeheer presentation as row with days countdown" width="400px">

The corresponding code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities glance card with the waste pickup countdown sensors
type: custom:auto-entities
card:
  type: glance
  title: 'Afvalkalender'
filter:
  include:
    - entity_id:  sensor.*waste*countdown
sort:
  method: state
  numeric: true
{% endraw %}
```

#### As list

The countdown entities sorted by days in a list.

<img src="images_afvalbeheer/days_countdown.png" alt="Days countdown" width="400px">

The corresponding code:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities card with the waste pickup countdown sensors
# Dashboard card code
type: custom:auto-entities
card:
  type: entities
  show_header_toggle: false
  state_color: false
filter:
  include:
    - entity_id: sensor.*waste_pickup_countdown
  exclude: null
show_empty: false
sort:
  method: state
  numeric: true
{% endraw %}
```

---
### Show conditional, only for the next 5 days

Show only the waste pickup for the upcoming 5 days.\
In this case there is only one pickup in the next 5 days, otherwise more entities will be visible.

<img src="images_afvalbeheer/pres_5days.png" alt="only for the next 5 days" width="400px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities card which only shows the waste pickups within the next 5 days
# Dashboard card code
type: custom:auto-entities
card:
  type: entities
filter:
  include:
    - entity_id: sensor.*_waste_pickup_countdown
      state 1: < 6
      state 2: '> 0'
{% endraw %}
```

---
### Show conditional, only for tomorrow

Show an element only when there is a waste pickup for tomorrow.
This sensor will be `sensor.waste_tomorrow`.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor which is true when any waste type has pickup tomorrow
# configuration.yaml
template:
  - sensor:
      - name: "Waste tomorrow"
        unique_id: waste_tomorrow
        state: >
          {{
            is_state('sensor.gft_waste_pickup_countdown', '1') or
            is_state('sensor.paper_waste_pickup_countdown', '1') or
            is_state('sensor.plastic_waste_pickup_countdown', '1') or
            is_state('sensor.rest_waste_pickup_countdown', '1')
          }}
{% endraw %}
```

---
### Mushroom element

On top of my dashboard, I also show a small [Mushroom](homeassistant_dashboard_card_mushroom) icon showing which trash can must be put outside.\
I have for each type a different color. Orange for plastic, green for green, blue for paper and gray for the gray container with rest trash.
These are all the possible visible icon options (only one is visible at the same time).

<img src="images_afvalbeheer/afvalbeheer_mushroom.png" alt="Mushroom conditional and colored" width="200px">

I also use my extra created countdown helper entities here.\
The condition is: If tomorrow some waste must be placed outside, it shows the corresponding colored trash can, otherwise there is no trash can visible in the circle.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Mushroom chip which only shows when waste has to be placed outside
# Dashboard card code
type: custom:mushroom-chips-card
chips:
  - chip: null
    type: template
    entity: sensor.cyclus_gft
    icon: mdi:trash-can-outline
    content: ''
    card_mod:
      style: |
        :host {
          --card-mod-icon-color:
          {% if states('sensor.gft_waste_pickup_countdown')|int == 1 %}
           green
          {% elif states('sensor.paper_waste_pickup_countdown')|int == 1 %}
           blue
          {% elif states('sensor.plastic_waste_pickup_countdown')|int == 1 %}
           orange
          {% elif states('sensor.rest_waste_pickup_countdown')|int == 1 %}
           brown
          {% else %}
           #1C1C1C
          {% endif %}
        }
{% endraw %}
```

---
## LED strip indicator

I created a [separate page](../projects/bin_day_led_strip_reminder) showing how I set up an LED strip under my dresser to light up the evening before trash bin day.

<div>
<a href="../projects/bin_day_led_strip_reminder">
<video autoplay loop muted playsinline width="1200" height="738" poster="/projects/images_bin_day/bin_day_ledstrip_animation_poster.jpg" aria-label="Bin day - LED strip reminder animation" style="width:100%; height:auto">
<source src="/projects/images_bin_day/bin_day_ledstrip_animation.mp4" type="video/mp4">
</video>
</a>
</div>

---

[<< See also my other Home Assistant dashboard examples](/homeassistant/)

[Home Assistant: Templates >>](homeassistant_templates)

[Home Assistant dashboard custom element: Auto-entities >>](homeassistant_dashboard_card_auto-entities)
