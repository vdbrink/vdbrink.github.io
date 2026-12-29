---
title: "Home Assistant dashboard: Chores"
description: "Build a Home Assistant dashboard to manage weekend chores where every family member can mark a task as done."
category: Home Assistant
tags: [HACS, Home Assistant, dashboard, auto-entities, HA Marketplace]
image: /homeassistant/images_chores/chores_banner.png
permalink: /homeassistant/homeassistant_dashboard_chores
last_modified_at: 2026-12-29
---

# Home Assistant dashboard: Chores

<img src="images_chores/chores_banner.png" alt="Chores banner" height="175px">

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right" alt="Home Assistant logo" height="100px"></a>

Here you find a Home Assistant (Lovelace) dashboard that I've created\
for managing my weekend chores.

<br/>
<img src="images_chores/anim_chores.gif" alt="Chores final result animation" width="300px">

---

## Table of Contents
<!-- TOC -->
* [Introduction](#introduction)
* [Functionalities](#functionalities)
* [Final result](#final-result)
* [Create the chores](#create-the-chores)
* [Create the dashboard](#create-the-dashboard)
* [Layout of the dashboard](#layout-of-the-dashboard)
* [Final dashboard code](#final-dashboard-code)
* [Reset the chores](#reset-the-chores)
* [Maintenance dashboard](#maintenance-dashboard)
* [Background](#background)
* [Credits](#credits)
* [Alternatives](#alternatives)
<!-- TOC -->

---

## Introduction

I was looking for a solution to manage the weekend chores, via Home Assistant, for myself and the rest of the family, where everyone can easily mark when they have finished one.

---

## Functionalities

My chore list must contain the following functionalities:
* I want to have a list of chores for every weekend and periodic chores.
* I want to see which chores I still have to do and which I already have done.
* I want to undo chores from closed to open.
* I want to have a separate list with all periodic chores, but in my dashboard I only want to see the chores I want to do this weekend.

---

## Final result

This is the final result, and what I describe here is how I achieved it.<br>
In the left column you see the weekly weekend chores and in the right column the periodic chores
I want to do this weekend.

If you have specific recurring chores separated per person, you can create for each person a separate column.

<img src="images_chores/chores_final_result.png" alt="Chores final result" width="600px">

---

## Create the chores

I have two types of chores, weekly and periodic chores.

To create the chores I create for each chore a new helper entity.

* Go to Settings > Devices & Services > tab Helpers.
* Click in the bottom right corner on + Create Helper.
* Choose from the list the type Toggle.
<img src="images_chores/chores_create_helper.png" alt="Create a toggle helper" width="400px">

* Enter a name for the chore and click on create.
* Search for the newly created chore by the given name and open it.
* Add a reference text to the entity ID, then you can later group the weekly chores together. I use `chore_r_` as my reference. So I have to change the Entity ID from `input_boolean.kattenbak` to `input_boolean.chore_r_kattenbak`.
<img src="images_chores/chores_edit_chore.png" alt="Edit the chore entity" width="400px">

* Choose a corresponding icon.
* Click on update to finish the first chore.

Repeat all these steps to create all your weekly chores.

> You can always add new chores; they will be added to the dashboard automatically.

For the periodic chores repeat also these steps, but use `chore_x_` as reference text.

> To hide temporary seasonal chores just change the reference text. Then they don't match on it, and they don't show up in the dashboard.

---

## Create the dashboard

Create a new view and edit it with the pencil icon to give it a title, icon and URL.

Set the `View type` to `Panel (1 card)` to let it use the full width.

<img src="images_chores/chores_view_settings.png" alt="Chores view settings" width="400px">

---

## Layout of the dashboard

To align everything you need to set up a framework for your layout.\
Below you find all the code together, but this is how it is configured.

* Add as base a horizontal stack (purple).
* Add two vertical stacks (red) to create two columns. This ensures that the cards in that stack stay in the same column, otherwise they jump from left to right.
* Add in each column two auto-entities (install via HACS) custom element (green).

<img src="images_chores/chores_frames.png" alt="Chores dashboard layout frames" width="400px">

* The top left card shows the open **weekly** chores with their toggle to mark them as completed.\
This uses the filter which contains entity ID `chore_r_` and has state `off`.
* The bottom left card shows the icons and text for the completed chores in a compact presentation. When you click on one of them, they move back to the open chores list.

The periodic chores work a bit differently. I only show the chores that have been changed in the last two days. Before the weekend starts, you must toggle the chores you want to do. Now only these will show up in the list and the rest is still hidden.

* The top right card shows the open **periodic** chores with their toggle to mark them as completed.\
  This uses the filter which contains entity ID `chore_x_` and has state `off` AND changed in the last 2 days.

---

## Final dashboard code

> You also need to install the [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) dashboard custom element via HACS to create this dashboard.

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-auto-entities&category=integration)

This is all the YAML code you need in your horizontal stack card.\
It contains the layout and the four cards.

<details markdown="1">
  <summary><b>> Click here to see all the required YAML code >></b></summary>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Complete chores dashboard
# Dashboard card code
type: horizontal-stack
cards:
  # left column
  - type: vertical-stack
    cards:
      # first card with open weekly chores
      - type: custom:auto-entities
        card:
          type: entities
          title: Weekend klusjes
          show_header_toggle: false
        filter:
          include:
            - entity_id: '*chore_r_*'
              state: 'off'
              options:
                tap_action:
                  action: toggle
          sort:
            method: name
            ignore_case: true
        sort:
          method: friendly_name
          numeric: false
          reverse: false
      # second card with closed weekly chores
      - type: custom:auto-entities
        card:
          type: glance
          show_state: false
          columns: 3
        filter:
          include:
            - entity_id: '*chore_r_*'
              state: 'on'
              options:
                tap_action:
                  action: toggle
          sort:
            method: name
            ignore_case: true
        sort:
          method: friendly_name
  # right column
  - type: vertical-stack
    cards:
      # first card with open periodic chores
      - type: custom:auto-entities
        card:
          title: Periodieke klusjes
          type: entities
          show_header_toggle: false
        filter:
          include:
            - entity_id: '*chore_x_*'
              state: 'off'
              # Show only the chores which are toggled in
              # the last 2880 minutes (2 days)
              last_changed: < 2880
              options:
                tap_action:
                  action: toggle
        sort:
          method: last_changed
          numeric: false
          reverse: false

      # second card with closed periodic chores
      - type: custom:auto-entities
        card:
          type: glance
          show_state: false
          columns: 3
        filter:
          include:
            - entity_id: '*chore_x_*'
              state: 'on'
              last_changed: < 2880
              options:
                tap_action:
                  action: toggle
        sort:
          method: last_changed
          numeric: false
          reverse: true
{% endraw %}
```
</details>

---

## Reset the chores
After the weekend, I automatically reset all the chores to the status open again.

To reset them, I first created an [old style group](https://www.home-assistant.io/integrations/group/#old-style-groups) in the groups.yaml file with all the chores defined in it.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Old style group with all the weekly chore input_booleans
chores:
  name: chores
  entities:
    - input_boolean.chore_r_kattenbak
    - input_boolean.chore_r_2
    - input_boolean.chore_r_3

    - input_boolean.chore_x_1
    - input_boolean.chore_x_2
    - input_boolean.chore_x_3
    ...etc
{% endraw %}
```
Then I created an automation (in automations.yaml or in Home Assistant itself) which gets triggered at 00:00 on Tuesday and toggles all the chores, defined in the `group.chores`, to the status off.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Automation which runs every Tuesday at 00:00 and turns off all chores
# automations.yaml
- id: '123'
  alias: reset_chores
  description: 'reset all chores'
  trigger: []
  condition:
    - condition: time
      weekday:
        - tue
      after: '00:00:00'
  action:
    - service: input_boolean.turn_off
      data: {}
      target:
        entity_id:
          - group.chores
  mode: single
{% endraw %}
```

> If you don't have a groups.yaml or automations.yaml file, create them in the directory next to configuration.yaml and add these two lines to this file.

```yaml
{% raw %}
group: !include groups.yaml
automation: !include automations.yaml
{% endraw %}
```

---

## Maintenance dashboard
I have a separate view where I can pick the periodic chores which I want to do this weekend.

Before the weekend, I can open this view and toggle the chores to off which I want to show up in my periodic list. Now they will be visible for two days in my chores dashboard.

<img src="images_chores/chores_periodic_maintenance.png" alt="Chores Maintenance" width="400px">

Create a new view and add an Entity card on it.\
Place the following code in it.
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Auto-entities card with all chores in one list
# Dashboard card code
type: custom:auto-entities
card:
  type: entities
  title: Alle klusjes
  show_header_toggle: false
filter:
  include:
    - entity_id: '*chore_x*'
      options:
        tap_action:
          action: toggle
  sort:
    method: name
    ignore_case: true
{% endraw %}
```

---

## Background

I was looking for a solution to manage the weekend chores for us.\
I did it before by writing down chores, from a list in an app, on the whiteboard.\
I'm trying to move, as much as possible, from the old-school whiteboard to a digital version with Home Assistant. With these recurring chores, this should be possible. I looked at different solutions for managing chores in Home Assistant.

I tried the old HA shopping list, but when you mark an item it is gone, and I could only make one list. Then I set up the Microsoft To-Do integration, so I could maintain it from the app. The downside here was that I couldn't undo chores and there was no good solution for periodic chores.

Then I found a solution with Home Assistant helpers. This is what I've worked out and fits all my needs for a while now.

---

## Credits

I got the inspiration for this approach from
https://smarthomepursuits.com/chore-tracking-with-point-system-in-home-assistant/

---

## Alternatives

There is also a Marketplace (HACS) integration where you can also manage your household tasks, [Chore Helper for Home Assistant](https://github.com/bmcclure/ha-chore-helper?tab=readme-ov-file#chore-helper-for-home-assistant)

---

[<< See also my other Home Assistant dashboard examples](/homeassistant/)
