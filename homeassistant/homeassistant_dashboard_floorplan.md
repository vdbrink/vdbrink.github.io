---
title: "Home Assistant floor plan dashboard: step by step"
description: "Turn your own floor plan image into an interactive Home Assistant dashboard: draw the plan, add icons and sensor values, and set click actions."
category: Home Assistant
tags: [HACS, Home Assistant, dashboard, floor plan, HA Marketplace]
image: /homeassistant/images_floorplan/banner2.png
permalink: /homeassistant/homeassistant_dashboard_floorplan
last_modified_at: 2026-12-29
---

# Home Assistant dashboard: Floor plan

<img src="images_floorplan/banner.png" alt="floor plan banner" height="100%">

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;" alt="Home Assistant logo" height="100px"></a>

This page explains how to create your own interactive floor plan for Home Assistant.

The main advantage of a floor plan dashboard is that it gives you a single, comprehensive overview of multiple statuses at once.

You can use a background image of your floor plan and overlay it with icons and sensor values, such as room temperatures, light controls, or motion detection indicators.
Clicking on an entity allows you to define specific follow-up actions based on your preferences.

---

## Table of Contents
<!-- TOC -->
  * [Introduction](#introduction)
  * [Get inspired](#get-inspired)
  * [Applications](#applications)
    * [Floorplanner.com](#floorplannercom)
    * [Sweet Home 3D](#sweet-home-3d)
  * [Creating your floor plan](#creating-your-floor-plan)
  * [Make it interactive](#make-it-interactive)
    * [Floor plan images](#floor-plan-images)
    * [Entity icons](#entity-icons)
    * [Entity labels](#entity-labels)
    * [Click, Double-click and Long-press actions](#click-double-click-and-long-press-actions)
    * [Rotations](#rotations)
    * [Scale icons](#scale-icons)
    * [Change icons](#change-icons)
    * [Overlays](#overlays)
    * [Change layer order](#change-layer-order)
<!-- TOC -->

---

## Introduction

The ability to create an interactive floor plan was the main reason I started using Home Assistant.\
Previously, I used an app to control lights and monitor temperatures, alongside Node-RED for automation.\
However, as I added more sensors to my network, it became increasingly difficult to get a quick overview of everything.

Searching for a solution, I discovered videos showcasing the floor plan capabilities of Home Assistant.\
With a floor plan, you can visualize detailed information about each room using icons, colors, and overlays.\
This provides a clear and comprehensive overview of your home, which inspired me to create my own interactive floor plan.

Here is an example of what it might look like.\
It may seem busy with icons and labels, but it gives a very fast overview of the sensors throughout the house.\
Since I know each room and what every icon means, the layout is logical and easy to read for me.

<a href="images_floorplan/floorplan_appartment.jpg">
<img src="images_floorplan/floorplan_appartment.jpg" alt="floor plan example" width="300px"></a>

You can also choose to use fewer colors.

<a href="images_floorplan/plan_with_less_colors.png">
<img src="images_floorplan/plan_with_less_colors.png" alt="floor plan example black/white" width="300px"></a>

Or only use the room walls and don't add furniture to the floor plan.

<a href="images_floorplan/plan_no_furniture.png">
<img src="images_floorplan/plan_no_furniture.png" alt="floor plan example no furniture" width="300px"></a>

It is up to you what works best for your own dashboard.

> Before you start, be aware that this takes a lot of time to create.\
> But it is worth it.

---

## Get inspired

Before you begin, explore examples of floor plans created by others to find inspiration.
Choose one that you like and use it as a reference for your own design.

Here are some sites where you can find such examples:
* <a href="https://www.google.com/search?q=floorplan+home+assistant&source=lnms&tbm=isch" target="_blank">Google: floor plan Home Assistant</a>
* <a href="https://www.pinterest.com/search/pins/?q=floorplan%20home%20assistant&rs=typed" target="_blank">Pinterest: floor plan Home Assistant</a>
* <a href="https://github.com/theone11/HomeAssistantConfig" target="_blank">https://github.com/theone11/HomeAssistantConfig</a>

---

## Applications

If you already have a digital version of your floor plan, you can use that as a starting point.

If you don't have one, there are two commonly used applications to create a floor plan.

### Floorplanner.com

<img src="images_floorplan/floorplanner-com.png" alt="floorplanner.com" height="100%">

[Floorplanner.com](https://www.floorplanner.com) is a free online tool to create a 3D model of your house.
It is easy to use, and even the free version gives you a lot of furniture options.
This is also the tool I used for my floor plan.

* You can use it everywhere because it's online
* No installation required

### Sweet Home 3D

<img src="images_floorplan/sweethome3d.png" alt="Sweet Home 3D" height="100%">

[Sweet Home 3D](https://www.sweethome3d.com/) is an application you need to install on your PC. It is available for all desktop platforms.

* You have your own data locally
* It has realistic light effects which you can use as an overlay

With this [Home Assistant Floor Plan Generator Plugin](https://github.com/shmuelzon/home-assistant-floor-plan/) you can export images directly in a format you can use in Home Assistant.

---

## Creating your floor plan
Once you have chosen an application, you can start.\
The first step is to create a basic digital map of your house by drawing the walls, doors, and windows. You can already start using that in your interactive floor plan.

It is always possible to create a fancier floor plan with the actual wall colors, floor types, and furniture.
That takes a lot of time, but it can be very rewarding.
Once you finish it, you can be proud of the result every time you use it.

Steps to take:
* Get online inspiration for what you want it to look like.
* Start by collecting the official dimensions of each room.
* Draw the walls and place the doors and windows.
* Then add the furniture to each room.
* Then, as an extra step, you can add floors and wall colors.
* After that, you can start adding the digital information:
  * Start with the light icons.
  * Add labels, such as the room temperature.

---

## Make it interactive

Your floor plan will be a layered model with the raw floor plan as the base, then a layer with entities, and on top of that overlays.

### Floor plan images

The first, bottom layer is the static image of your floor plan.

Use the picture card element and upload the image to the `www` directory, also known as `/local/`, in Home Assistant.

<img src="images_floorplan/base_layer.png" alt="base floor plan image" height="150px">

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements card with a floor plan image
# Dashboard card code
type: picture-elements
image: /local/base.png
elements:
  ...
{% endraw %}
```

---

### Entity icons

Entity icons (`state-icon`) show the icon of an entity.\
By default, when you click on it, it toggles or shows the details.

<img src="images_floorplan/entity_icons.png" alt="Entity icons" height="150px">

```yaml
{% raw %}
# Dashboard card code
- type: state-icon
  title: motion
  entity: binary_sensor.motion_occupancy
  style:
    top: 34%
    left: 47%
{% endraw %}
```

---

### Entity labels

Entity labels (`state-label`) show the text value of an entity.

To format a temperature, see [rounded temperature sensors](homeassistant_dashboard_formatting#rounded-temperature-sensors).

<img src="images_floorplan/entity_labels.png" alt="Entity labels" height="100px">

```yaml
{% raw %}
# Dashboard card code
- type: state-label
  title: temp at room X
  entity: sensor.temp_temperature_rounded
  style:
    top: 6%
    left: 45%
    width: 10px
    text-align: left
    font-size: 0.8em
    font-weight: bold
    color: '#FFF'
{% endraw %}
```

#### Open different view on click

I use rounded temperature values on my map, but when I click on it, I want to see the normal temperature value with decimals.
For this you need the extra HACS module [hass-browser_mod](https://github.com/thomasloven/hass-browser_mod).

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=hass-browser_mod&category=integration)

```yaml
{% raw %}
# Dashboard card code
- type: state-label
  title: Living temperature
  entity: sensor.tempX_temperature_rounded
  tap_action:
    action: fire-dom-event
    browser_mod:
      service: browser_mod.more_info
      data:
        entity: sensor.tempX_temperature
{% endraw %}
```

---

### Click, Double-click and Long-press actions

With click actions (`tap_action`), double-click (`double_tap_action`), and long-press (`hold_action`), you can ignore the click (`none`),
toggle the status (`toggle`), navigate to another card (`navigate`),
show more info in a popup (`more-info`), or call a script (`call-service`).

#### Click: No action
```yaml
{% raw %}
tap_action:
  action: none
{% endraw %}
```

#### Click: Toggle status (default)
```yaml
{% raw %}
tap_action:
  action: toggle
{% endraw %}
```

#### Click: Navigate to another card
```yaml
{% raw %}
tap_action:
  action: navigate
  navigation_path: /lovelace/weather
{% endraw %}
```

#### Click: More info
```yaml
{% raw %}
tap_action:
  action: more-info
{% endraw %}
```

#### Click: Service call
```yaml
{% raw %}
tap_action:
  action: call-service
  service: script.do_something
{% endraw %}
```

See also [the Home Assistant action documentation](https://www.home-assistant.io/dashboards/actions/) for the full list.

---

### Rotations

You can rotate icons at any angle.

<img src="images_floorplan/rotations.png" alt="rotations" height="100px">

```yaml
{% raw %}
style:
  top: 72%
  left: 90%
  rotate: degrees(90)
{% endraw %}
```

Or with

```yaml
{% raw %}
- type: state-icon
  entity: binary_sensor.chair_occupied
  style:
    top: 10%
    left: 20%
    transform: rotate(180deg)
{% endraw %}
```

---

### Scale icons

You can change the size of an icon by defining the `scale` property under `style`.

<img src="images_floorplan/scale.png" alt="scale" height="50px">

```yaml
{% raw %}
- type: state-icon
  entity: switch.xxx
  style:
    top: 47%
    left: 62%
    scale: 150%
{% endraw %}
```



---

### Change icons

You can override the default icon for each entity.

```yaml
{% raw %}
- type: state-icon
  icon: mdi:cctv
{% endraw %}
```

---

### Overlays

With overlays, you can darken a room to indicate that no one is there or that no lights are on.

<img src="images_floorplan/entities.png" alt="overlay on" height="150px">
&nbsp; &nbsp;
<img src="images_floorplan/entity_icons.png" alt="overlay off" height="150px">

If you use rooms in your floor plan and they all have 90-degree angles, you can use a single small [black](images/black.png) square image to create the semi-transparent overlay.
With the right settings, you can scale it to any size by changing the `style` and `aspect_ratio` values.

In this example, I use a smart plug as the entity for the overlay.
When the plug has the state `on`, it is fully transparent, and when it is `off`, it is 75% opaque.
That way, you still see all the elements, but with a dark layer over the room.

The `tap_action` is disabled here.
You can also choose to control the switch by clicking the icon.

Sometimes you need to create a binary helper sensor to indicate when the layer should be active, for example when the lux value is above a certain threshold.
<details markdown="1">
  <summary><b>Click here to see an example of a binary helper sensor</b></summary>

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor used as helper for a floor plan overlay
# configuration.yaml
template:
  - binary_sensor:
      - name: "Overlay x"
        unique_id: overlay_x
        state: >-
          {{ is_state('sensor.motion_illuminance_lux', 1) > 5 }}
{% endraw %}
```
</details>

Overlay based on the binary helper sensor.
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Picture elements overlay, based on the helper binary sensor
# Dashboard card code
- type: image
  entity: binary_sensor.overlay_x
  title: overlay
  tap_action:
    action: none
  image: /local/black.png
  aspect_ratio: 10x8.1
  style:
    top: 54%
    left: 49%
    width: 48%
    height: 2%
  state_filter:
    'on': opacity(0%)
    'off': opacity(75%)
{% endraw %}
```

---

### Change layer order

When you cannot click on an entity, you need to change the order in the list.
The higher it is in your YAML file, the higher it is in the layer order.

---

That's it from my side.
I hope this information is useful and inspires you to create your own interactive floor plan in Home Assistant.

---

## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/">
<img src="/homeassistant/images/ha_banner.png" alt="Home Assistant dashboards" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard examples</strong><p>See also my other Home Assistant tips and tricks.</p></div>
</a>
</div>
