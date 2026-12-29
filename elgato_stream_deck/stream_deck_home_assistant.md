---
title: "Elgato Stream Deck - Home Assistant integration"
description: "Control and monitor Home Assistant from an Elgato Stream Deck: toggle lights and sockets, show live sensor values and trigger scripts with one key press."
category: Projects
tags: [Stream Deck, Home Assistant, lamps, sensor, CO2, desk, AC, hardware]
image: /elgato_stream_deck/home_assistant/images/home-assistant_stream_deck_integration.png
permalink: /elgato_stream_deck/stream_deck_home_assistant
last_modified_at: 2026-10-21
---

# Elgato Stream Deck - Home Assistant integration

*With the Home Assistant plugin*

Don't you know what a Stream Deck is? Check [here first](/elgato_stream_deck).

<img src="/elgato_stream_deck/home_assistant/images/home-assistant_stream_deck_integration.gif" alt="Home Assistant integration" width="100%" />
<em style="display:block; text-align:center">HA dashboard next to the Stream Deck app, fast and interactive integration</em>

Control and visualize your Home Assistant entities direct with your [Elgato Stream Deck](/elgato_stream_deck)!
This is possible with
the [Stream Deck Home Assistant plugin](/elgato_stream_deck/stream_deck_button_actions#home-assistant).

What you can control and show on the Stream Deck:

- [Toggle lights, with the live on/off state and light color on the key](#lights-control)
- [Switch smart sockets on or off and see which devices are still powered](#smart-socket-control)
- [Show live sensor values, like the current office temperature, humidity, CO2](#show-current-states-like-temperature-humidity-co2)
- [Turn a non-smart air conditioner on or off via an IR transmitter](#ac-control-via-ir)
- [Open your camera stream dashboard with a single key press](#direct-open-camera-streams)

---

## Lights control

Toggle a Home Assistant `light` entity with a single key press.
The key icon follows the live state of the lamp: a bright, colored bulb when the lamp is on and a pale bulb when it's
off.
The bulb color also reflects the current light color, like my AI user input required lamp which lights ups on my desk to trigger me, check [AI user input notification light](/ai/ai-user-input-needed-notification-light) for all details about this project.

<div style="display:flex; justify-content:center; gap:10px; flex-wrap:wrap;">
<div style="text-align:center">
<a href="/ai/ai-user-input-needed-notification-light">
<img src="home_assistant/actions/ha_light_ai_action.png" alt="Stream Deck key AI action lamp" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">AI action required light</em>
</div>
</div>

## Smart socket control

Turn smart plugs (`switch` entities) on or off, like the chargers for my phone and batteries or the heater under my desk.
The toggle icon shows the actual state: gray when off, colored when on.
So you can see at a glance which devices are still powered, without opening the Home Assistant dashboard.

<div style="display:flex; justify-content:center; gap:10px; flex-wrap:wrap;">
<div style="text-align:center">
<img src="home_assistant/actions/ha_power_switch_phone_charger.png" alt="Stream Deck key phone charger off" style="max-height:80px; width:auto;">
<em style="display:block; text-align:center">phone charger (off)</em>
</div>
<div style="text-align:center">
<img src="home_assistant/actions/ha_power_switch_battery_charger.png" alt="Stream Deck key battery charger on" style="max-height:80px; width:auto;">
<em style="display:block; text-align:center">battery charger (on)</em>
</div>
</div>

## Show current states like temperature, humidity, CO2

A key doesn't have to trigger an action, it can also be used as a small display.
These keys shows the current value of a CO2, humidity and temperature `sensor` entity, updated live when the sensor reports a new value.

<div style="display:flex; justify-content:center; gap:10px; flex-wrap:wrap;">
<div style="text-align:center">
<img src="home_assistant/actions/ha_states.png" alt="room values visible on your Stream Deck" style="max-height:80px; width:auto;">
<em style="display:block; text-align:center">live room values visible on your Stream Deck</em>
</div>
</div>

## AC control via IR

My air conditioner has no smart connection, only an infrared remote.
With a [Zigbee IR transmitter](/zigbee/smart_infrared_transmitter_receiver) controlled by Home Assistant I can send the same IR codes as the original air conditioner remote.\
This key toggles a template switch in Home Assistant which sends the IR on/off code via Zigbee2MQTT to the air conditioner.
Now I can control my air conditioner directly from Home Assistant with automations or manually from my Stream Deck.

<div style="display:flex; justify-content:center; gap:10px; flex-wrap:wrap;">
<div style="text-align:center">
<a href="/zigbee/smart_infrared_transmitter_receiver">
<img src="home_assistant/actions/ha_ac_ir.png" alt="control IR air conditioner on/off via my Stream Deck" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">control IR air conditioner on/off via a Stream Deck</em>
</div>

<div style="text-align:center">
<a href="/zigbee/smart_infrared_transmitter_receiver">
<img src="/zigbee/images_infrared/airco_remote.webp" alt="air conditioner with remote" style="max-height:80px; width:auto;" />
</a>
</div>
</div>

<br>

This is a diagram of how it technically works:

<a href="/elgato_stream_deck/home_assistant/images/ir_flow_diagram.png">
<img src="/elgato_stream_deck/home_assistant/images/ir_flow_diagram.png" alt="Stream Deck to air conditioner flow diagram" width="100%" />
</a>
<em style="display:block; text-align:center">Stream Deck -> Home Assistant -> Zigbee2MQTT -> Zigbee IR transmitter -> AC</em>

## Direct open camera streams

With a single button click you can open your Home Assistant dashboard where your camera stream are visible.

Create a view on your Home Assistant dasboard and use a button that opens a browser page of that url.
Download [this example button](/elgato_stream_deck/stream_deck_button_actions#home-assistant-builtin).

---

## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/elgato_stream_deck">
<img src="/elgato_stream_deck/images/actions_sd_app.png" alt="Elgato Stream Deck" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Stream Deck</span><strong>Elgato Stream Deck</strong><p>Read more about the Stream Deck and what it can do.</p></div>
</a>
<a class="hp-card hp-tile" href="/zigbee/smart_infrared_transmitter_receiver">
<img src="/zigbee/images_infrared/ir_buttons_ha.png" alt="Automate infrared devices in Home Assistant" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>Automate infrared devices</strong><p>How to make dumb infrared devices smart with a Zigbee IR transmitter.</p></div>
</a>
<a class="hp-card hp-tile" href="/homeassistant/index">
<img src="/homeassistant/images/ha_banner.png" alt="Home Assistant" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant</strong><p>My Home Assistant pages: dashboards, hardware and integrations.</p></div>
</a>
<a class="hp-card hp-tile" href="/ai/ai-user-input-needed-notification-light">
<img src="/projects/images_noti_light/banner_noti_light.png" alt="Claude Code and Codex user input notification light" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">AI</span><strong>Claude Code and Codex user input notification light</strong><p>A lamp on my desk that lights up when Claude Code or Codex needs my input.</p></div>
</a>
</div>