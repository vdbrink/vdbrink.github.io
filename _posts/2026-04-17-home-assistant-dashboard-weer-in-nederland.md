---
layout: default
title: "Feed: Home Assistant dashboard - Weer in Nederland"
description: "Home Assistant dashboard voor het weer in Nederland: Buienradar, KNMI weeralarm, pollen en voorspellingen, met kant-en-klare YAML voorbeelden."
date: 2026-04-17
lang: nl
locale: nl_NL
tags: [Home Assistant, weather, dashboard, Dutch, HACS, HA Marketplace, weer]
permalink: /home-assistant-dashboard-weer-in-nederland
image: /homeassistant/images_weather/buienradar.png
last_modified_at: 2026-12-27
---

# Feed: Home Assistant dashboard - Weer in Nederland

*As an exception this post is in Dutch.*

Nederlanders praten graag over het weer! 
Dan moet je ook op de hoogte zijn van alle weersverwachtingen.
Er is online heel veel weer data beschikbaar, dit kun je vervolgens ook allemaal tonen op je Home Assistant dashboard.

Hier heb ik wat voorbeelden waarvan ik de YAML en de bijbehorende HACS-integratie beschreven heb staan hier op mijn site.

> Klik op een screenshot om naar de desbetreffende beschrijving van deze weergave te gaan.

## Voorspellingen

Huidig weer en voorspelling voor de komende 3 dagen.\
HACS `clock-weather-card`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#animated-weather-predictions">
    <img width="450px" src="/homeassistant/images_hacs/hacs_clock-weather-card.png" alt="huidig weer en voorspelling voor de komende 3 dagen" />
</a>

Voorspelling voor de komende 5 dagen en per uur.\
HACS `clock-weather-card`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#animated-weather-predictions">
    <img width="450px" src="/homeassistant/images_weather/weather_per_hour.jpg" alt="voorspelling voor de komende 5 dagen en per uur" />
</a>

Huidig weer en de voorspelling voor de komende uren.\
HACS `weather-chart-card`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#weather-predictions">
    <img width="450px" src="/homeassistant/images_hacs/hacs_weather-chart-card.png" alt="huidig weer en de voorspelling voor de komende uren" />
</a>

Dezelfde integratie maar met andere instellingen.\
Alleen de min en max temperatuur en neerslag voor vandaag en de voorspellingen voor de komende 5 dagen.\
HACS `weather-chart-card`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#example-2">
    <img width="450px" src="/homeassistant/images_hacs/hacs_weather-chart-card2.png" alt="weer voor vandaag en de voorspellingen voor de komende 5 dagen" />
</a>

---
## Regen

Neerslag verwachting o.b.v. data van Buienradar en/of Buienalarm.\
HACS `Neerslag App`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#neerslag-app">
    <img width="450px" src="https://github.com/aex351/home-assistant-neerslag-app/raw/main/documentation/example.png" alt="neerslag verwachting" />
</a>

Geanimeerde neerslag voor de komende uren van heel nederland.\
HACS `Buienradar`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#rain-radar-animated">
    <img width="450px" src="/homeassistant/images_weather/buienradar.gif" alt="geanimeerde neerslag" />
</a>

Andere geanimeerde weergave van nederland met de neerslag hoeveelheid.\
Iframe: `weeronline.nl`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#rain-radar">
    <img width="450px" src="/homeassistant/images_weather/rain_radar_animated.png" alt="geanimeerde neerslag" />
</a>

Statische afbeelding van het neerslag overschot van de afgelopen maanden.\
Bron: KNMI

<a href="/homeassistant/homeassistant_dashboard_weather_nl#precipitation-surplus-neerslagoverschot">
    <img src="/homeassistant/images_weather/weather_neerslagoverschot.png" alt="neerslagoverschot" width="400px">
</a>

---
## Onweer

Geanimeerde weergave van de hoeveelheid onweer, in te stellen per plaats.\
Iframe: `blitzortung.org`

<a href="/homeassistant/homeassistant_dashboard_weather#lightning-and-thunderstorm">
    <img width="450px" src="/homeassistant/images_weather/thunderstorm.jpg" alt="onweer" />
</a>

---
## Weer alarm

Weeralarm code en omschrijving.\
Bron: KNMI

<a href="/homeassistant/homeassistant_dashboard_weather_nl#weather-alarm">
    <img width="450px" src="/homeassistant/images_weather/weather_alarm_knmi.png" alt="weer alarm" />
</a>

Weer alarm per provincie.\
Bron: KNMI

<a href="/homeassistant/homeassistant_dashboard_weather_nl#weather-alarm-map">
    <img width="450px" src="/homeassistant/images_weather/weather_alarm_map_knmi.jpg" alt="weer alarm kaart" />
</a>

Weer alarm tekst.\
Bron: KNMI

<a href="/homeassistant/homeassistant_dashboard_weather_nl#conditional-weather-alarm-2">
    <img src="/homeassistant/images_weather/weather_alarm_knmi_colored_background.png" alt="weer alarm" width="400px">
</a>

---
## Pollen

Statische afbeelding met het totaal aantal pollen.\
Bron: `Pollennieuws.nl`

<a href="/homeassistant/homeassistant_dashboard_weather_nl#pollen">
    <img width="450px" src="/homeassistant/images_weather/pollennieuws.png" alt="Pollen" />
</a>

Verchillende presentatie van onkruid, grassen en bomen. Ook info per boom soort.\
HACS: `Kleenex Pollen Radar`

<a href="/homeassistant/homeassistant_hacs_kleenex">
    <img src="/homeassistant/images_kleenex/kleenex_advanced_presentation.png" alt="Kleenex pollen" width="450px">
</a>

<a href="/homeassistant/homeassistant_hacs_kleenex">
    <img src="/homeassistant/images_kleenex/attribute_tree_data_apexcharts.jpg" alt="Kleenex pollen per boom voorspelling" width="450px">
</a>

<a href="/homeassistant/homeassistant_hacs_kleenex">
    <img src="/homeassistant/images_kleenex/attribute_tree_data_tile.jpg" alt="Kleenex pollen per boom" width="450px">
</a>

---
## Gerelateerde artikelen

<div class="hp-tiles hp-options">
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_templates_nl">
<img src="/homeassistant/images/home_assistant_logo.png" alt="Home Assistant dashboard: Voorbeeld templates NL" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Voorbeeld templates NL</strong><p>Nederlandse templates voor je dashboard, zoals een welkomstboodschap, het weer voor vandaag en kledingadvies.</p></div>
</a>
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_weather_station">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90 weather station</strong><p>Weerstation met wind, regen, temperatuur, UV en meer, lokaal via Zigbee in Home Assistant (Engelstalig).</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_hacs_afvalbeheer">
<img src="/homeassistant/images_afvalbeheer/pres_list_icon_date.png" alt="Home Assistant - Afvalbeheer" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Integratie</span><strong>HACS Afvalbeheer</strong><p>Stel de Afvalbeheer integratie in en toon de ophaaldagen van je afval (Engelstalig).</p></div>
</a>
</div>

