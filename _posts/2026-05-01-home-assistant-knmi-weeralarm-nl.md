---
layout: default
title: "Feed: Home Assistant dashboard - KNMI Weeralarm NL"
description: "Toon de KNMI weeralarm waarschuwingen direct op je Home Assistant dashboard, met een kleurcode per provincie en een voorbeeld in YAML."
date: 2026-05-01
lang: nl
locale: nl_NL
tags: [Home Assistant, weather, dashboard, Dutch, alarm]
image: /homeassistant/images_weather/weather_alarm_banner.png
permalink: /home-assistant-dashboard-knmi-weeralarm-nl
last_modified_at: 2026-12-21
---

# Feed: Home Assistant dashboard - KNMI Weeralarm NL

<br>
Integreer de KNMI weer alarm data direct op je eigen Home Assistant dashboard.

Het KNMI heeft een [site](https://www.knmi.nl/nederland-nu/weer/waarschuwingen/) waar ze weer waarschuwingen afgeven.
Hoe mooi is het om deze data ook geïntegreerd op je eigen dashboard te tonen!

<img src="/homeassistant/images_weather/knmi_weather_alarm_site.png" alt="KNMI weer waarschuwingen" width="450px">

<em>De weerwaarschuwing website van het KNMI.</em>

Dit is een screenshot van hoe deze data er bij mij op mijn fysieke dashboard uitziet.\
Zodra er een weer alarm actief is wordt de bijbehorende tekst pas getoond en de achtergrond kleur is in de bijbehorende alarm kleur.

<img src="/homeassistant/images_weather/weather_alarm_banner.png" alt="weer alarm" width="450px">

Om dit te realiseren moet je eerst een Webscraper toevoegen om de data van de KNMI site af te halen en om te zetten naar data in twee sensoren.
Daarna kun je zelf kiezen hoe je dit vervolgens wilt presenteren.

Ga naar de pagina (Engelse uitleg) **Home Assistant dashboard: Weather in The Netherlands** naar het hoofdstuk [Weather alarm ](/homeassistant/homeassistant_dashboard_weather_nl#weather-alarm) om te zien hoe je dit zelf kunt realiseren.
Hier staan meerdere voorbeelden hoe je deze data kunt presenteren.

Ik zie graag screenshots tegemoet hoe het weeralarm er bij jullie nu uit ziet!

---
## Gerelateerde artikelen

<div class="hp-tiles hp-options">
<a class="hp-card hp-tile" href="/home-assistant-dashboard-weer-in-nederland">
<img src="/homeassistant/images_weather/thunderstorm.jpg" alt="Live onweer data op het Home Assistant dashboard" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Weer in Nederland</strong><p>Meer weer integraties, zoals de twee andere uit mijn screenshot, met o.a. live onweer data, regen en pollen.</p></div>
</a>
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_weather_station">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90 weather station</strong><p>Weerstation met wind, regen, temperatuur, UV en meer, lokaal via Zigbee in Home Assistant (Engelstalig).</p></div>
</a>
</div>

