---
title: "Node-RED + Home Assistant: Rain expected"
description: "Handle Home Assistant rain forecast data (Neerslag App) in a Node-RED flow."
category: Node-RED
tags: [Node-RED, Home Assistant, rain, weather, Dutch]
permalink: /node-red/node-red_home-assistant_buienalarm_rain_expected
last_modified_at: 2026-12-29
---

{% capture imgHeight %}50{% endcapture %}

# Node-RED + Home Assistant: Rain expected


<a href="node-red_home-assistant">
<img src="../homeassistant/images/home_assistant_logo.png" style="float: right;" alt="Home Assistant logo" height="100px">
<img style="float: right;margin-left:15px" src="images/node-red_logo.png" height="100px" alt="Node-RED logo">
</a>

See [initial setup](node-red_home-assistant#initial-setup) for the required additional nodes and setup.

---

## Skylight close based on HA Buienradar entity
You need to install the 'Neerslag App' integration in HA.
Now you have the entity sensor.neerslag_buienalarm_regen_data with this as data.
The field start_human is the current time and each value in precip is the amount of expected rain for another 5 minutes.

```
data:
success: true
start: 1687884300
start_human: '18:45'
temp: 20
delta: 300
precip:
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0
  - 0.1
  - 0
  - 0
  - 0
  - 0
  - 0
levels:
  light: 0.25
  moderate: 1
  heavy: 2.5
```

---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/node-red/node-red_home-assistant">
<img src="/node-red/images/node-red_logo.png" alt="Node-RED logo" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Node-RED</span><strong>Node-RED and Home Assistant</strong><p>Combine Node-RED and Home Assistant: required nodes and examples to let both work together.</p></div>
</a>
<a class="hp-card hp-tile" href="/ideas/home_automation_ideas">
<img src="/ideas/images/idea.png" alt="Home automation ideas" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Ideas</span><strong>Home automation ideas</strong><p>More ideas, like a notification to close the window when rain is expected.</p></div>
</a>
</div>
