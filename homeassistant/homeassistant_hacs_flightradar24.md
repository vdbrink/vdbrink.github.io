---
title: "Home Assistant - Flightradar24"
description: "Show the airplanes above your location in Home Assistant with the HACS Flightradar24 integration: a dashboard card with photo, airline, model and route."
category: Home Assistant
tags: [HACS, Home Assistant, dashboard, HA Marketplace]
image: /homeassistant/images_flightradar24/flightradar24_card.png
permalink: /homeassistant/homeassistant_hacs_flightradar24
last_modified_at: 2026-12-29
---

# Home Assistant - Flightradar24

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;margin-left:15px" alt="Home Assistant logo" height="100px"></a>

Here you find a Home Assistant dashboard example for the custom Marketplace (HACS) integration **Flightradar24**, which you can easily use on your own dashboard.

This integration adds sensors to Home Assistant with the flights that are currently in the area around your location. 
You don't need a Flightradar24 subscription or registration for it.

Check the git repository to find all the options: [https://github.com/AlexandrErohin/home-assistant-flightradar24](https://github.com/AlexandrErohin/home-assistant-flightradar24)

<a href="images_flightradar24/flightradar24_intro.png" style="display:block; text-align:center">
<img src="images_flightradar24/flightradar24_intro.png" alt="Home Assistant card with two flights, showing the aircraft photo, airline, model, flight number and route" width="447px">
</a>
<em style="display:block; text-align:center">flights currently in the area, with photo, airline, model, flight number and route</em>

---
## Table of Contents
<!-- TOC -->
  * [Introduction](#introduction)
  * [Requirements](#requirements)
  * [Installation](#installation)
    * [Flightradar24 integration](#flightradar24-integration)
    * [card-mod](#card-mod)
  * [Configuration](#configuration)
  * [Sensors](#sensors)
  * [Flights card](#flights-card)
    * [Dashboard code](#dashboard-code)
    * [Adjust the card](#adjust-the-card)
    * [Distance](#distance)
    * [Sort by your current location](#sort-by-your-current-location)
  * [Live view on the website](#live-view-on-the-website)
  * [Related articles](#related-articles)
<!-- TOC -->

---

## Introduction

When an airplane flies over, I want to see on my dashboard which one it is and where it is going.
I made a compact card which shows this for every flight in the area:

* A small photo of the aircraft, which opens the flight on the Flightradar24 website when you click on it
* The airline, the aircraft model and the flight number
* The departure and arrival city, each with the flag of the country

Not every flight has all this information. A medical helicopter, for example, has no departure or arrival airport. The card hides the values that are empty.

<a href="images_flightradar24/flightradar24_card.png" style="display:block; text-align:center">
<img src="images_flightradar24/flightradar24_card.png" alt="Home Assistant card with two flights, showing the aircraft photo, airline, model, flight number and route" width="447px">
</a>
<em style="display:block; text-align:center">flights currently in the area, with photo, airline, model, flight number and route</em>

---

## Requirements

You need these two Marketplace (HACS) items for how I present the card on this page:

* [Flightradar24](https://github.com/AlexandrErohin/home-assistant-flightradar24): the integration that provides the flight data
* [card-mod](https://github.com/thomasloven/lovelace-card-mod): adds custom CSS to a card, used here to hide the table borders

---

## Installation

### Flightradar24 integration

Install this integration, via this button, into your own Home Assistant instance.

[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=AlexandrErohin&repository=home-assistant-flightradar24&category=integration)

Restart Home Assistant after the installation if it asks for it.

### card-mod

With [card-mod](homeassistant_dashboard_hacs#card-mod-3-lovelace-card-mod) you can add custom CSS styling to your dashboard cards. Install it via this button.

[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thomasloven&repository=lovelace-card-mod&category=integration)

Refresh your browser after the installation, otherwise the styling isn't loaded yet.

You find more examples of what you can do with it on my [styling page](homeassistant_dashboard_styling).

---

## Configuration

Flightradar24 is configured via the UI:

1. Go to **Settings** > **Devices & services**.
2. Click on **Add integration** and search for `Flightradar24`.
3. Check the latitude, longitude and radius of the area you want to follow. The default values are already filled in.
4. Click on **Submit**.

> After the installation, and after every restart of Home Assistant, it can take some minutes before all flights are visible.

Keep the radius small if you only want to see the airplanes above your house. A larger area means more flights, and Flightradar24 limits the number of automated requests. The developer advises a scan interval between 20 and 60 seconds.

---

## Sensors

These are the sensors for the flights in your area:

| Sensor             | Description                                      |
|--------------------|--------------------------------------------------|
| Current in area    | Flights that are in your area now                |
| Entered area       | Flights that just entered your area              |
| Exited area        | Flights that just left your area                 |
| Additional tracked | Flights you follow yourself, outside your area   |

The state of each sensor is the number of flights. The details of every flight are in the attribute `flights`.
The card on this page uses `sensor.flightradar24_current_in_area`.

---

## Flights card

The card adds a row for every flight in the area, so it grows when it gets busier in the air.

<a href="images_flightradar24/flightradar24_card_3_flights.png" style="display:block; text-align:center">
<img src="images_flightradar24/flightradar24_card_3_flights.png" alt="Home Assistant card with three flights from and to Amsterdam" width="494px">
</a>
<em style="display:block; text-align:center">three flights in the area at the same time, from and to Amsterdam</em>

At a busy moment, the list gets a lot longer:

<a href="images_flightradar24/flightradar24_card_7_flights.png" style="display:block; text-align:center">
<img src="images_flightradar24/flightradar24_card_7_flights.png" alt="Home Assistant card with seven flights in the area" width="500px">
</a>
<em style="display:block; text-align:center">a busy moment with seven flights in the area</em>

When a flight has no route, like the medical helicopter below, only the first line is shown. It also has no flight number, so the card shows the callsign `LIFELN2` instead.

<a href="images_flightradar24/flightradar24_card_helicopter.png" style="display:block; text-align:center">
<img src="images_flightradar24/flightradar24_card_helicopter.png" alt="Home Assistant card with three airplanes and a medical helicopter without a route" width="500px">
</a>
<em style="display:block; text-align:center">three airplanes and a medical helicopter without a route</em>

### Dashboard code

Add a new **Manual** card to your dashboard and paste this code.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Markdown card with all flights which are currently in your area
# Dashboard card code
type: markdown
visibility:
  - condition: numeric_state
    entity: sensor.flightradar24_current_in_area
    above: 0
content: |
  {%- macro place(city, code, country) -%}
    {%- if code -%}<img src="https://flagsapi.com/{{ code }}/shiny/16.png" title="{{ country or code }}" alt="">&nbsp;{%- endif -%}
    {{- city or country or '' -}}
  {%- endmacro -%}
  {%- set sensor = 'sensor.flightradar24_current_in_area' -%}
  {%- set flights = state_attr(sensor, 'flights') | default([], true) -%}
  {%- set flights = (flights | selectattr('distance', 'number') | sort(attribute='distance')) + (flights | rejectattr('distance', 'number') | list) -%}
  {%- set latitude = state_attr(sensor, 'latitude') -%}
  {%- set longitude = state_attr(sensor, 'longitude') -%}
  <table role="presentation" border="0" width="100%">
  {%- for flight in flights -%}
    {%- set airline = flight.get('airline') or flight.get('airline_short') -%}
    {%- set model = flight.get('aircraft_model') or flight.get('aircraft_code') -%}
    {%- set number = flight.get('flight_number') or flight.get('callsign') -%}
    {%- set tracked = flight.get('tracked_type') or 'live' -%}
    {%- set status = tracked if tracked != 'live' else none -%}
    {%- set distance_text = (flight.get('distance') | round(1) ~ ' km') if flight.get('distance') is number else none -%}
    {%- set photo = flight.get('aircraft_photo_small') -%}
    {%- set flight_id = flight.get('id') -%}
    {%- set url_name = flight.get('callsign') or flight.get('flight_number') or flight.get('aircraft_registration') -%}
    {%- set url = 'https://www.flightradar24.com/' ~ url_name ~ '/' ~ flight_id if flight_id and url_name else none -%}
    {%- set origin = place(flight.get('airport_origin_city'), flight.get('airport_origin_country_code'), flight.get('airport_origin_country_name')) -%}
    {%- set destination = place(flight.get('airport_destination_city'), flight.get('airport_destination_country_code'), flight.get('airport_destination_country_name')) -%}
    <tr>
    <td width="130" valign="middle">
    {%- if url -%}<a href="{{ url }}" target="_blank" title="Open on Flightradar24">{%- endif -%}
    {%- if photo -%}<img src="{{ photo }}" width="120" alt="Open on Flightradar24">
    {%- else -%}<ha-icon icon="mdi:airplane"></ha-icon>
    {%- endif -%}
    {%- if url -%}</a>{%- endif -%}
    </td>
    <td valign="middle">
    {{- [airline, model, status, number, distance_text] | select | join(' - ') -}}
    {%- if origin and destination -%}<br>{{ origin }} → {{ destination }}
    {%- elif origin -%}<br>From {{ origin }}
    {%- elif destination -%}<br>To {{ destination }}
    {%- endif -%}
    </td>
    </tr>
  {%- endfor -%}
  </table>
  {%- if latitude and longitude -%}
  <a href="https://www.flightradar24.com/{{ latitude | round(2) }},{{ longitude | round(2) }}/11" target="_blank">Live view on Flightradar24</a>
  {%- endif -%}
card_mod:
  style:
    ha-markdown $: |
      table, tr, td {
        border: none !important;
      }
      td {
        vertical-align: middle !important;
      }
{% endraw %}
```

### Adjust the card

* **Always show the card**: by default, the card is only visible when there is at least one flight in the area. Remove the `visibility` block to always show it.
* **Larger photo**: change `width="120"` and `width="130"`. Use `aircraft_photo_medium` instead of `aircraft_photo_small` for a photo wider than 200 pixels.
* **Callsign instead of flight number**: swap `flight_number` and `callsign` in the line that starts with `set number`.

---

## Live view on the website

The link at the bottom of the card opens the live map on the Flightradar24 website, centered on the area you configured in the integration.
The number `11` at the end of the link is the zoom level. A lower number shows a larger area.

---

## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/">
<img src="/homeassistant/images/ha_banner.png" alt="Home Assistant dashboards" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard examples</strong><p>See also my other Home Assistant tips and tricks.</p></div>
</a>
<a class="hp-card hp-tile" href="homeassistant_dashboard_styling">
<img src="/homeassistant/images_styling/colored_background.png" alt="Home Assistant dashboard styling" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Styling</strong><p>Change the color of icons, states and backgrounds with card-mod.</p></div>
</a>
<a class="hp-card hp-tile" href="homeassistant_templates">
<img src="/homeassistant/images_templates/ha_templates_banner.png" alt="Home Assistant: Templates" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Templates</strong><p>Template examples and how to create, debug and use your own helper templates and sensors.</p></div>
</a>
<a class="hp-card hp-tile" href="homeassistant_automations_without_devices">
<img src="/homeassistant/images_weather/overview_weather_elements.png" alt="Home Assistant automations without devices" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Automations without devices</strong><p>Use online data like weather, bin days, pollen and flights, no smart devices needed.</p></div>
</a>
</div>
