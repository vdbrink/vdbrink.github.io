---
title: "Home Assistant kiosk mode: wall tablet setup guide"
description: "Hide the Home Assistant sidebar and header, and run your dashboard fullscreen on a wall tablet. With Fully Kiosk Browser settings for Android."
category: Home Assistant
tags: [HACS, Home Assistant, hardware, dashboard, Android, weather, tablet, kiosk, HA Marketplace, smart socket, desk, stretch display]
image: /homeassistant/images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png
permalink: /homeassistant/homeassistant_dashboard_tablet_in_kiosk_mode
last_modified_at: 2026-12-29
---

# Home Assistant dashboard:<br>on a tablet in Kiosk mode
*With Fully Kiosk Browser*

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;" alt="Home Assistant logo" height="100px"></a>
Home Assistant has multiple ways to show you the dashboard.
It has an Android native app which can be used on an Android tablet or phone, or you can browse to the frontend on any device with a browser.
In all these scenarios, you see all Home Assistant side and top menu items, can edit all screens, and can see the browser with its URL.

If you want to show only the content of a single dashboard in fullscreen, you need to define this page in kiosk mode.

Here you can read how to configure it.

<a href="images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png">
<img src="images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png" alt="Home Assistant dashboard in kiosk mode" width="100%">
</a>
<em>Example of a Home Assistant dashboard presented on a tablet.</em>

---
## Table of Contents
<!-- TOC -->
  * [What is Kiosk mode?](#what-is-kiosk-mode)
  * [Set Home Assistant in Kiosk mode](#set-home-assistant-in-kiosk-mode)
    * [Hide side toolbar](#hide-side-toolbar)
    * [Hide top toolbar](#hide-top-toolbar)
      * [Swipe to other dashboard view](#swipe-to-other-dashboard-view)
  * [Tablet hardware](#tablet-hardware)
    * [Tablet as wall panel](#tablet-as-wall-panel)
    * [Stand](#stand)
    * [Only charge tablet battery when needed](#only-charge-tablet-battery-when-needed)
  * [Set a tablet in Kiosk mode](#set-a-tablet-in-kiosk-mode)
    * [Fullscreen browser](#fullscreen-browser)
    * [Android kiosk app - Fully Kiosk Browser](#android-kiosk-app---fully-kiosk-browser)
    * [iOS iPad kiosk app - Kiosker](#ios-ipad-kiosk-app---kiosker)
  * [Configure Android Fully Kiosk Browser](#configure-android-fully-kiosk-browser)
    * [Enable remote admin](#enable-remote-admin)
    * [Auto screen on](#auto-screen-on)
    * [Auto screen off](#auto-screen-off)
  * [Create a tablet dashboard](#create-a-tablet-dashboard)
    * [What's on my dashboard](#whats-on-my-dashboard)
      * [Basic elements](#basic-elements)
      * [Optional elements](#optional-elements)
        * [YAML how to make elements conditional](#yaml-how-to-make-elements-conditional)
      * [Fullscreen camera stream](#fullscreen-camera-stream)
  * [Related articles](#related-articles)
<!-- TOC -->

---
## What is Kiosk mode?

<img src="images_tablet_in_kiosk_mode/kiosk.jpg" alt="kiosk example" style="float:right;margin-left:20px" height="200px">
A kiosk is a standalone computer with a touchscreen (also like a tablet) which runs a single website.
It has only limited functionality.

An example of a kiosk is a terminal used to order a meal in a fast-food restaurant.\
In the background, this is just a website or application with payment functionality attached to it.
When it is in a public place, it is also restricted, without access to the rest of the computer or browser.

In the context of Home Assistant, we want access to a single overview dashboard without menu items.

---
## Set Home Assistant in Kiosk mode

By default, you only want to show a single page on the tablet without the default toolbars to navigate to other dashboards.

### Hide side toolbar

There is a setting for the user to hide the side menu by default.
In the side toolbar, select the last item: the currently logged-in user.
This shows a list of settings, one of which is `Always hide the sidebar`.

The best way is to create a custom user for your tablet and enable the feature to hide the sidebar.
Use a different user on your desktop and phone so the default menu items still show there.

<img src="images_tablet_in_kiosk_mode/hide_sidebar.png" alt="hide sidebar in Home Assistant" height="200px" />

### Hide top toolbar

We want to hide this top menu by default.
This can be achieved with the integration **kiosk-mode**.

<img src="images_layout_stretch/hide_top_menu.png" alt="hide top menu" width="400px" />

Install the **kiosk-mode** integration via this button\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=NemesisRE&repository=kiosk-mode&category=integration)

Once installed, some dashboard properties have to be set in the raw dashboard editor.

To set these properties, select the three dots in the top-right corner of the dashboard in edit mode, and select `Raw configuration editor`.

<img src="images_layout_stretch/raw_config_editor.png" alt="Raw configuration editor" height="200px" />
<img src="images_tablet_in_kiosk_mode/hide_header.png" alt="hide header in Home Assistant" height="200px" />

See all possible configuration parameters at [https://github.com/NemesisRE/kiosk-mode](https://github.com/NemesisRE/kiosk-mode)

To hide the top bar, it is enough to define `hide_header: true`.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Dashboard raw configuration which hides the top header (kiosk mode) with hide_header.
# Raw configuration editor
kiosk_mode:
  hide_header: true
views:
  ...
{% endraw %}
```

<br>

To show the top toolbar again, add `?disable_km=` to the URL.

#### Swipe to other dashboard view

You can still swipe left/right to go to other defined views on the same dashboard without using the extra top toolbar.

This is possible with the Marketplace (HACS) integration `Swipe Navigation`.

Repo: [https://github.com/zanna-37/hass-swipe-navigation](https://github.com/zanna-37/hass-swipe-navigation)

Install this integration, via this button, into your own Home Assistant instance.\
[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=zanna-37&repository=hass-swipe-navigation&category=integration)

---
## Tablet hardware

The tablet is the hardware that shows your dashboard all day, so the choice of device and how you power it matters.

### Tablet as wall panel

I myself use a Samsung 10" Android tablet as a display for Home Assistant.\
If I had to buy a new display today for my Home Assistant screen, it would be one of these Android tablets with a higher resolution:

* {{imgBasket}}**Lenovo Tab M11** - 11" with a resolution of 1920x1200 
[(Amazon US)](https://amzn.to/4fqXqAy#ad) 
[(Amazon)](https://amzn.to/43kPQ3g#ad)
* {{imgBasket}}**Samsung Galaxy Tab A9+** - 11" with a resolution of 1920x1200 
[(Amazon US)](https://amzn.to/4g7b101#ad) 
[(Amazon)](https://amzn.to/4xgkqsp#ad)

### Stand

A stand keeps the tablet at a good viewing position on your desk or shelf, without mounting it to the wall.
I use an adjustable display holder which can stretch to hold devices from 4.7" up to 17.3", so it also fits a tablet.
The stand itself can adjust in height and angle.

<div class="hp-tiles hp-options hp-full">
<div class="hp-card hp-tile">
<a href="https://s.click.aliexpress.com/e/_Dek5V2b" target="_blank"><img src="/projects/images_stretch_display/holder.webp" alt="Display holder" loading="lazy"></a>
<div class="hp-tile-body"><span class="hp-chip">Holder</span><strong>Display holder</strong>
<p>The mount can stretch to hold devices in a range of 4.7" - 17.3".</p>
<p class="hp-store-links"><img src="/buy/images/basket.png" alt=""><a href="https://s.click.aliexpress.com/e/_Dek5V2b" target="_blank">AliExpress</a></p></div>
</div>
</div>

### Only charge tablet battery when needed

I have a [Zigbee smart socket](/buy/zigbee_smart_socket) connected to my tablet.
To avoid damaging the battery, I only charge it when needed.
If the battery level drops below 15%, I charge it until it reaches at least 80%, and then turn the power off again.
This way, it always is enough charged without charging it all day.

The app [Fully Kiosk Browser](#configure-android-fully-kiosk-browser) can push tablet and other kiosk state data to the MQTT topic `fully/deviceInfo/<hash>`.
One of those properties is `batteryLevel`; based on this value, I trigger an automation to control the smart socket to charge the tablet.

With [Fully Kiosk Browser](#android-kiosk-app---fully-kiosk-browser) it's also possible to turn the screen off when there is no one nearby or when it's too dark in the room.

<div class="hp-tiles hp-options">
<div class="hp-card hp-tile hp-tile-stretch">
<img src="/esphome/orcon_images/blitzwolf_shp-15_zigbee_socket.jpg" alt="Smart power socket with power measurement" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Smart socket</span><strong>Smart power socket with power measurement</strong>
<p>I use the Zigbee EU BlitzWolf SHP.</p>
<p class="hp-store-links"><a class="hp-stretch-link" href="/buy/zigbee_smart_socket">Buy tips</a></p></div>
</div>
</div>

---
## Set a tablet in Kiosk mode

To show a dashboard on a tablet, you can open a browser and go to the Home Assistant dashboard URL and use that as the dashboard.
The downside is that you lose a lot of screen space to the OS and browser controls.
Better is to show only the page content in fullscreen.

### Fullscreen browser

Browsers also support kiosk mode on their own.
From a single website, you can create a Progressive Web App that hides the browser menus and URL.

In Chrome, open the page you want to convert into a single app.
Go to the menu, select `Cast, save and share`, then select `Install page as app...`.

<a href="images_tablet_in_kiosk_mode/chrome_create_app_from_url.png">
<img src="images_tablet_in_kiosk_mode/chrome_create_app_from_url.png" alt="create an app from a page" height="300px" />
</a>

<em>How to create an app in Chrome from a single page.</em>

Now you only have a small top bar.
Even this can be removed by choosing the `Full screen` option.

<a href="images_tablet_in_kiosk_mode/chrome_run_url_as_app.png">
<img src="images_tablet_in_kiosk_mode/chrome_run_url_as_app.png" alt="page running as an app in Chrome" height="200px" />
</a>

<em>Page as an app in fullscreen</em>

This app can also be cast to a TV!

### Android kiosk app - Fully Kiosk Browser

If you want to show a page in fullscreen on an Android tablet,
the app [Fully Kiosk Browser](#configure-android-fully-kiosk-browser) can do this and much more.

There is a free version with a watermark and limited functionality.
For [&euro; 7.90 + VAT](https://www.fully-kiosk.com/en/#license) you can buy an unlimited lifetime single PC license.

It has many features; I use these:
* Define a URL to load on startup:
  * Automatically load the latest state of the page on startup.
* Light detection via the camera:
  * Disable the screen if the room is completely dark.
* Nearby detection:
  * Enable the screen when someone is nearby.
* Remote screen on/off via an API call:
  * Enable the screen when someone enters the room.
  * Disable the screen at a certain time or without presence.
* Monitor the battery level:
  * Control a smart socket to charge the tablet only between 15% and 80%.

<br>
It has many more features!
[See here the full list of features.](https://www.fully-kiosk.com/en/#configuration)

### iOS iPad kiosk app - Kiosker

For the iPad, the app [Kiosker: Fullscreen Web Kiosk](https://apps.apple.com/nl/app/kiosker-fullscreen-web-kiosk/id1481691530)
can be used to define a page that runs in kiosk mode.

Do you know better options for iOS? Please let me know!

---
## Configure Android Fully Kiosk Browser

The Android app [Fully Kiosk Browser](https://www.fully-kiosk.com/en/#main) can be used to control the tablet remotely.

<a href="images_tablet_in_kiosk_mode/fully_remote_admin_settings.png">
<img src="images_tablet_in_kiosk_mode/fully_remote_admin_settings.png" alt="Fully Kiosk Browser change settings" height="200px" />
</a> &nbsp;
<a href="images_tablet_in_kiosk_mode/fully_remote_admin_commands.png">
<img src="images_tablet_in_kiosk_mode/fully_remote_admin_commands.png" alt="Fully Kiosk Browser trigger commands" height="200px" style="text-align:left"/>
</a>

### Enable remote admin

<a href="images_tablet_in_kiosk_mode/fully_remote_admin.png">
<img src="images_tablet_in_kiosk_mode/fully_remote_admin.png" alt="Fully Kiosk Browser remote admin" height="200px" />
</a>

### Auto screen on

Using the API GET call `http://192.168.1.x:2323/?cmd=screenOn&password=<password>`
you can turn the screen on.

### Auto screen off

Using the API GET call `http://192.168.1.x:2323/?cmd=screenOff&password=<password>`
you can turn the screen off.

---
## Create a tablet dashboard

Before you start with your dashboard ask yourself the following questions:

* Horizontal or vertical?
* How much data do you want to show, what resolution do you need/have?
* Two, three, more columns?
* Do you want to show data conditional?
* Which data do you want to show?
  * Date and time
  * Weather: current, forecast, alarms, temperatures, air pressure
  * Important house states: open doors, windows, CO2 levels, temperatures
  * Camera views
  * Calendar: Trash, birthdays, appointments
  * Latest news
<br>
Check my [Home Assistant dashboard examples](/homeassistant/), the [visual overview of dashboard cards](/homeassistant/homeassistant_dashboard_examples_overview) or the [stretch layout dashboard elements](/homeassistant/homeassistant_dashboard_stretch_layout#dashboard-elements)
for copy-paste examples in these categories.
<br>
Or continue reading to see more examples.

---
### What's on my dashboard

#### Basic elements

This screenshot is an interactive, clickable image of my dashboard.
You can click on a dashboard element and you get redirected to the card details.

<script src="https://code.jquery.com/jquery-3.5.1.min.js" integrity="sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0=" crossorigin="anonymous"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/maphilight/1.4.0/jquery.maphilight.min.js"></script>

<map name="my-dashboard">
  <area
    shape="rect"
    coords="40,0,200,40"
    href="/homeassistant/homeassistant_dashboard_date_time#time-and-date"
    alt="time" />
  <area
    shape="rect"
    coords="30,45,200,75"
    href="/homeassistant/homeassistant_dashboard_date_time#time-and-date"
    alt="date" />
 <area
    shape="rect"
    coords="0,75,230,95"
    href="/homeassistant/homeassistant_dashboard_card_mushroom"
    alt="mushrooms" />
<area
    shape="rect"
    coords="0,95,230,200"
    href="/homeassistant/homeassistant_dashboard_latest_news#news-headline-nunl"
    alt="news headline" />
<area
    shape="rect"
    coords="0,200,230,240"
    href="/homeassistant/homeassistant_dashboard_hacs#birthday-reminder-card"
    alt="upcoming birthdays" />
<area
    shape="rect"
    coords="0,240,230,310"
    href="/homeassistant/homeassistant_hacs_afvalbeheer"
    alt="bin days countdown" />
<!-- second column -->
<area
    shape="rect"
    coords="230,0,460,110"
    href="/homeassistant/homeassistant_dashboard_stretch_layout#flexible-horseshoe-card"
    alt="outside temperature" />
<area
    shape="rect"
    coords="230,110,460,210"
    href="/homeassistant/homeassistant_dashboard_stretch_layout#room-temperature"
    alt="air pressure" />
<area
    shape="rect"
    coords="230,210,350,320"
     href="/homeassistant/homeassistant_dashboard_stretch_layout#flexible-horseshoe-card"
    alt="temp inside" />
<area
    shape="rect"
    coords="350,210,460,320"
    href="/homeassistant/homeassistant_dashboard_stretch_layout#room-temperature"
    alt="CO2" />
<area
    shape="rect"
    coords="230,320,460,400"
    href="/homeassistant/homeassistant_dashboard_card_mushroom#welcome-text-and-weather-forecast-for-today-dutch"
    alt="textual weather" />
<!-- third column -->
<area
    shape="rect"
    coords="460,0,700,140"
    href="/homeassistant/homeassistant_dashboard_weather_nl#weeronline"
    alt="weather forecast" />
<area
    shape="rect"
    coords="460,140,700,310"
    href="/homeassistant/homeassistant_dashboard_weather_nl#rain-radar-animated"
    alt="buienradar" />
</map>
<img usemap="#my-dashboard" src="images_tablet_in_kiosk_mode/ha_on_tablet_in_kiosk_mode1.png" alt="Home Assistant dashboard in kiosk mode" width="100%" class="maparea" />
<em>Clickable dashboard: each element is linked to the corresponding code</em>

#### Optional elements

On my dashboard, I also have elements that are hidden by default and only visible when it is relevant.

My optional elements are:
* [Rain prediction graph](/homeassistant/homeassistant_dashboard_weather_nl#neerslag-app), only if [rain is expected](/homeassistant/homeassistant_templates#any-rain-expected) in the upcoming hours
* [Trash can reminder, if tomorrow is pickup day](/homeassistant/homeassistant_hacs_afvalbeheer)
* [Weather alert text](/homeassistant/homeassistant_dashboard_weather_nl#conditional-weather-alarm-1), only if [there is a weather alarm](/homeassistant/homeassistant_dashboard_weather_nl#conditional-weather-alarm-1)
* [Camera stream](/homeassistant/homeassistant_dashboard_frigate#show-live-rtsp-streams), only if [someone is detected](/homeassistant/homeassistant_dashboard_frigate#front-door-detection-mode) at the front door
* [Upcoming birthdays](/homeassistant/homeassistant_dashboard_hacs#birthday-reminder-card), only if someone has their birthday within X days
* Mushrooms:
    * [Bigger trash can icon](/homeassistant/homeassistant_dashboard_card_mushroom#bigger-icon), if [tomorrow is bin day](/homeassistant/homeassistant_templates#is-tomorrow-a-trash-bin-day)
    * [CO2 level](/esphome/co2_scd40#dashboard-graphic-with-levels), if it is too high
    * [Amount of open windows](/homeassistant/homeassistant_templates#count-the-number-of-open-windows)
    * [Package delivered](/projects/packages-mailbox-allux-600) in my package box
    * [Mail delivered](/projects/smart_mailbox), in the [last 30 minutes](/homeassistant/homeassistant_templates#mail-delivered-in-the-last-30-minutes)
    * [Water/leak detected!](/homeassistant/homeassistant_templates#diy-sink-leak-status)
    * Rain amount, if any rain has fallen today
    * Is it nice to sit outside? Based on many [outdoor weather station sensor values](/buy/zigbee_weather_station) (temperature, humidity, wind, UV index)
    * Text if there must be meat or fish out of the freezer for the dish of tomorrow, based on the [meal planner](/homeassistant/homeassistant_dashboard_mealie#out-of-the-freezer-the-evening-before), only show after 21:00

<br>

<map name="my-dashboard-conditional">
  <area
    shape="rect"
    coords="40,0,200,55"
    href="/homeassistant/homeassistant_dashboard_date_time#time-and-date"
    alt="time" />
  <area
    shape="rect"
    coords="30,50,200,90"
    href="/homeassistant/homeassistant_dashboard_date_time#time-and-date"
    alt="date" />
 <area
    shape="rect"
    coords="35,85,85,145"
    href="/homeassistant/homeassistant_dashboard_card_mushroom#bigger-icon"
    alt="mushrooms" />
<area
    shape="rect"
    coords="0,145,230,300"
    href="/homeassistant/homeassistant_dashboard_weather_nl#neerslag-app"
    alt="rain expected" />
<area
    shape="rect"
    coords="0,300,230,460"
    href="/homeassistant/homeassistant_dashboard_latest_news#news-headline-nunl"
    alt="news headline" />
<!-- second column -->
<area
    shape="rect"
    coords="230,5,460,115"
    href="/homeassistant/homeassistant_dashboard_stretch_layout#flexible-horseshoe-card"
    alt="outside temperature" />
<area
    shape="rect"
    coords="230,115,460,220"
    href="/homeassistant/homeassistant_dashboard_stretch_layout#room-temperature"
    alt="air pressure" />
<area
    shape="rect"
    coords="230,220,350,330"
     href="/homeassistant/homeassistant_dashboard_stretch_layout#flexible-horseshoe-card"
    alt="temp inside" />
<area
    shape="rect"
    coords="350,220,460,330"
    href="/homeassistant/homeassistant_dashboard_stretch_layout#room-temperature"
    alt="CO2" />
<area
    shape="rect"
    coords="230,330,460,410"
    href="/homeassistant/homeassistant_dashboard_card_mushroom#welcome-text-and-weather-forecast-for-today-dutch"
    alt="textual weather" />
<!-- third column -->
<area
    shape="rect"
    coords="460,0,700,135"
    href="/homeassistant/homeassistant_dashboard_weather_nl#weeronline"
    alt="weather forecast" />
<area
    shape="rect"
    coords="460,135,700,220"
    href="/homeassistant/homeassistant_dashboard_weather_nl#conditional-weather-alarm-2"
    alt="weather alarm" />
<area
    shape="rect"
    coords="460,220,700,400"
    href="/homeassistant/homeassistant_dashboard_weather_nl#rain-radar-animated"
    alt="buienradar" />
</map>
<img usemap="#my-dashboard-conditional" src="images_tablet_in_kiosk_mode/ha_on_tablet_optional_elements.jpg" alt="Home Assistant dashboard in kiosk mode with optional elements" width="100%" class="maparea" />
<em>Clickable dashboard: each element is linked to the corresponding code</em>

##### YAML how to make elements conditional

For each condition you need a sensor with a state you can toggle on when the element should be visible.
If this doesn't exist yet, you can create it with a template sensor.
I have a page with many examples of how to create these sensors: [Home Assistant templates](/homeassistant/homeassistant_templates).

This is how you can define a conditional **Mushroom** element to show only the large bin icon when tomorrow is a bin day.

You need to have the boolean sensor [waste_tomorrow](/homeassistant/homeassistant_templates#is-tomorrow-a-trash-bin-day) created for this condition.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Mushroom chips card with a chip which only shows when tomorrow is a waste bin day.
# Dashboard card code
- type: custom:mushroom-chips-card
  chips:
    - type: conditional
      conditions:
        - entity: sensor.waste_tomorrow
          state: "true"
      chip:
        type: template
        entity: sensor.cyclus_gft
        icon: mdi:trash-can-outline
        content: ""
{% endraw %}
```
<br>

This is how you can define a conditional **camera stream** element to show only the live stream feed if an extra helper sensor is set to state "on".
This can be set manually with a toggle on the dashboard (to activate it if you expect someone) or automatically when someone is detected on the camera.

You need the boolean helper sensor [frontdoor_detection_mode](/homeassistant/homeassistant_dashboard_frigate#front-door-detection-mode) for this condition.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Conditional card which shows the WebRTC camera stream when the front door detection mode is on.
# Dashboard card code
- type: conditional
  conditions:
      - condition: state
        entity: input_boolean.frontdoor_detection_mode
        state: "on"
  card:
    type: custom:webrtc-camera
    url: rtsp://....
{% endraw %}
```

#### Fullscreen camera stream

If you want to show a fullscreen overlay popup when a person is detected by a camera, take a look at the page
[Home Assistant dashboard: Fullscreen camera stream](/homeassistant/homeassistant_dashboard_fullscreen_camera_stream) for how to set this up.

---

## Related articles

<div class="hp-tiles hp-options">
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_examples_overview">
<img src="/homeassistant/images_layout/ha_layout_banner.png" alt="Home Assistant dashboard: Examples overview" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Visual overview of dashboard cards</strong><p>Visual overview of dashboard examples, from weather and pollen to date and time.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_stretch_layout">
<img src="/projects/images_stretch_display/office_display_closeup.jpg" alt="Home Assistant dashboard: Stretch Display Layout" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Stretch Display Layout</strong><p>A Home Assistant dashboard for a stretched display, with the dashboard elements I use.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_hacs">
<img src="/homeassistant/images/home_assistant_logo.png" alt="Home Assistant dashboard: Awesome HA Marketplace custom elements" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Custom elements</span><strong>Awesome HA Marketplace custom elements</strong><p>Awesome HA Marketplace custom elements for your dashboard, such as the birthday card.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_card_mushroom">
<img src="/homeassistant/images_mushroom/mushroom_examples.png" alt="Home Assistant dashboard card: Mushroom" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard card</span><strong>Mushroom</strong><p>Add small elements on top of your dashboard.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_latest_news">
<img src="/homeassistant/images/news_headline.png" alt="Home Assistant dashboard: Latest news" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Latest news</strong><p>Scrape the latest news headline and show it on your dashboard.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_weather_nl">
<img src="/homeassistant/images_weather/rain_radar_animated.png" alt="Home Assistant dashboard: Weather in The Netherlands" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Weather in The Netherlands</strong><p>Rain radar, Buienradar, Weeronline, expected rain and weather alarms.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_templates">
<img src="/homeassistant/images_templates/ha_templates_banner.png" alt="Home Assistant: Templates" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Templates</span><strong>Templates</strong><p>Home Assistant template examples and how to create them.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_fullscreen_camera_stream">
<img src="/homeassistant/images_camera_stream/ha_camera_popup.gif" alt="Home Assistant dashboard: Fullscreen camera stream" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Fullscreen camera stream</strong><p>Show your camera stream as fullscreen popup when a person is detected.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_dashboard_mealie">
<img src="/homeassistant/images_mealie/mealie1_ha_integration.png" alt="Home Assistant dashboard: Mealie Recipe Manager" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Dashboard</span><strong>Mealie Recipe Manager</strong><p>Install and integrate the recipe and meal planner Mealie into Home Assistant.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/homeassistant_hacs_afvalbeheer">
<img src="/homeassistant/images_afvalbeheer/pres_list_icon_date.png" alt="Home Assistant - Afvalbeheer" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Integration</span><strong>HACS Afvalbeheer</strong><p>Set up the Afvalbeheer integration and show the waste pickup days.</p></div>
</a>
<a class="hp-card hp-tile" href="/elgato_stream_deck/stream_deck_home_assistant">
<img src="/elgato_stream_deck/home_assistant/images/home-assistant_stream_deck_integration.png" alt="Elgato Stream Deck - Home Assistant integration" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Stream Deck</span><strong>Elgato Stream Deck - Home Assistant integration</strong><p>Want physical buttons next to your dashboard? Control Home Assistant with a Stream Deck.</p></div>
</a>
<a class="hp-card hp-tile" href="/zigbee/shelly_ecowitt_ws90_weather_station">
<img src="/zigbee/images_weather_station/shelly_ecowitt_ws90_weather_station.jpg" alt="Shelly Ecowitt WS90 Zigbee weather station" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Shelly Ecowitt WS90 weather station</strong><p>Weather station with wind, rain, temperature and UV for your dashboard, locally over Zigbee.</p></div>
</a>
</div>

---

I hope these elements are also useful for you!
Any tips or suggestions are always welcome.

<script>
$(function() {
    $('.maparea').maphilight();
});
</script>
