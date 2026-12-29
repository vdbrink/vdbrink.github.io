---
title: "Home Assistant automations without devices"
description: "Home Assistant automations without devices: use weather, rain, pollen, bin days, flights and website data as triggers, with copy-paste YAML examples."
category: Home Assistant
tags: [Home Assistant, dashboard]
image: /homeassistant/images/ha_banner.png
permalink: /homeassistant/homeassistant_automations_without_devices
last_modified_at: 2026-12-29
---

# Home Assistant automations without devices

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;margin-left:20px" alt="Home Assistant logo" height="100px"></a>

Even without smart devices you can use Home Assistant dashboard.

A lot of useful data is available online or already inside Home Assistant itself, such as the weather forecast, expected rain, the pollen level, the bin days and a Meal planner.

On this page you find examples based on that data, and an overview of all my pages where no extra device is needed.
The only things you need are a running Home Assistant.

<a href="https://github.com/aex351/home-assistant-neerslag-app/raw/main/documentation/example.png">
<img src="https://github.com/aex351/home-assistant-neerslag-app/raw/main/documentation/example.png" alt="Neerslag App card with the expected rain from Buienalarm and Buienradar" style="display:block; margin:0 auto; max-width:100%" width="450px" loading="lazy" decoding="async">
</a>
<em style="display:block; text-align:center">expected rain on the dashboard with the Neerslag App, no rain sensor needed</em>

---
## Table of Contents
<!-- TOC -->
  * [Data sources without a device](#data-sources-without-a-device)
  * [Weather pages](#weather-pages)
  * [Online data pages](#online-data-pages)
  * [Date, time and household pages](#date-time-and-household-pages)
  * [Related articles](#related-articles)
<!-- TOC -->

---
## Data sources without a device

A lot of data can be shown on your Home Assistant dashboard which comes from the internet and based on these data also automations can be made. A few examples are:

| Data                    | Example automation                             | How to add it                                                                      |
|:------------------------|:-----------------------------------------------|:-----------------------------------------------------------------------------------|
| Weather forecast        | Warn for frost in the coming night             | [Weather](homeassistant_dashboard_weather)                                         |
| Expected rain (NL)      | Reminder to close the windows            | [Neerslag App](homeassistant_dashboard_weather_nl#neerslag-app)                    |
| Weather alarm (NL)      | Notification when the KNMI alarm code changes  | [Weather alarm](homeassistant_dashboard_weather_nl#weather-alarm)                  |
| Northern lights         | Alert when the aurora is possibly visible      | [Aurora Borealis](homeassistant_aurora)                                            |
| Pollen level            | Status of the pollen level | [Kleenex Pollen Radar](homeassistant_hacs_kleenex)                                 |
| Waste collection        | Reminder the evening before bin day            | [Afvalbeheer](homeassistant_hacs_afvalbeheer)                                      |
| Airplanes               | Notification when an airplane enters your area | [Flightradar24](homeassistant_hacs_flightradar24)                                  |
| Any website or API      | Act on energy prices or the latest news        | [Web Scraper](homeassistant_web_scraper)                                           |
| Recipes and meal plan   | Reminder to get dinner out of the freezer      | [Mealie](homeassistant_dashboard_mealie#out-of-the-freezer-the-evening-before)     |

---
## Weather pages

All the data on these pages comes from online weather services. You don't need your own weather station.

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_weather">
<img src="/homeassistant/images_hacs/hacs_weather-chart-card.png" alt="Weather chart card with the forecast temperatures" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Weather</span><strong>Weather forecast</strong><p>Cards for the forecast per day and per hour, wind, lightning and thunderstorms.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_weather_nl">
<img src="/homeassistant/images_weather/rain_radar_animated.png" alt="Animated rain radar of the Netherlands" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Weather</span><strong>Weather in The Netherlands</strong><p>Rain radar, Buienradar, Weeronline, expected rain and the KNMI weather alarm.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_hacs_kleenex">
<img src="/homeassistant/images_kleenex/kleenex_advanced_presentation.png" alt="Pollen levels for grass, trees and weeds" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Pollen</span><strong>Kleenex Pollen Radar</strong><p>The current pollen levels and the forecast for grass, trees and weeds.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_aurora">
<img src="/homeassistant/images_aurora/northernlight.jpg" alt="Northern lights in the Netherlands" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Weather</span><strong>Aurora Borealis alert</strong><p>Get an alert when the chance of seeing the northern lights is high.</p></div>
</a>
</div>

---
## Online data pages

Show online website data direct on your own Home Assistant dashboard.

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_hacs_afvalbeheer">
<img src="/homeassistant/images_afvalbeheer/kliko.jpg" alt="Waste bin" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Bin day</span><strong>Afvalbeheer</strong><p>The waste collection calendar for the Netherlands and Belgium.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_latest_news">
<img src="/homeassistant/images/news_headline.png" alt="Latest nu.nl news headline on the dashboard" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">News</span><strong>Latest news</strong><p>Show the latest news headline on your dashboard.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_hacs_flightradar24">
<img src="/homeassistant/images_flightradar24/flightradar24_card.png" alt="Flightradar24 flights card" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Flights</span><strong>Flightradar24</strong><p>Show the airplanes above your location with photo, airline and route.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_web_scraper">
<img src="/homeassistant/images_web_scraper/ha_webscraper.png" alt="Home Assistant web scraper" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Scrape</span><strong>Web Scraper</strong><p>Turn text from almost any website or API into a sensor.</p></div>
</a>
</div>

---
## Date, time and household pages

These pages work with the clock, templates, helpers or other software. Some of the examples on the date & time and template pages do use a device, but most of them don't.

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_date_time">
<img src="/homeassistant/images/home_assistant_logo.png" alt="Home Assistant logo" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Date &amp; Time</strong><p>Countdowns, durations and Dutch date formats.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_mealie">
<img src="/homeassistant/images_mealie/mealie1_ha_integration.png" alt="Mealie meal planner in Home Assistant" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Kitchen</span><strong>Mealie recipe manager</strong><p>Recipes, a week menu and a reminder to get dinner out of the freezer.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_templates">
<img src="/homeassistant/images_templates/ha_templates_banner.png" alt="Home Assistant template examples" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Templates</span><strong>Templates</strong><p>Day countdowns, day or night, rain conditions and the moon phase.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_chores">
<img src="/homeassistant/images_chores/chores_banner.png" alt="Chores dashboard" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Household</span><strong>Chores</strong><p>Manage the weekly chores and reset them automatically.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_templates_nl">
<img src="/homeassistant/images_templates/what_to_wear.png" alt="Clothing advice based on the temperature" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Templates</span><strong>Dutch templates</strong><p>Welcome text, today's weather and clothing advice in Dutch.</p></div>
</a>
</div>

---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/">
<img src="/homeassistant/images/ha_banner.png" alt="Home Assistant dashboards" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard examples</strong><p>See also my other Home Assistant tips and tricks.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_examples_overview">
<img src="/homeassistant/images_layout/ha_layout_banner.png" alt="Home Assistant dashboard examples overview" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Visual overview of dashboard cards</strong><p>A visual overview of all kinds of dashboard elements.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_tablet_in_kiosk_mode">
<img src="/homeassistant/images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png" alt="Home Assistant dashboard on a tablet in kiosk mode" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Tablet in kiosk mode</strong><p>Show your dashboard with all this data on a wall tablet.</p></div>
</a>
<a class="hp-card hp-tile" href="/ideas/home_automation_ideas">
<img src="/ideas/images/idea.png" alt="Home automation ideas" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Ideas</span><strong>Home automation ideas</strong><p>More ideas, based on the rooms and devices in and around your house.</p></div>
</a>
</div>
