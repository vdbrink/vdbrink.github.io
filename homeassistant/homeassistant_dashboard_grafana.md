---
title: "Home Assistant dashboard: Grafana integration"
description: "Embed Grafana graphs in your Home Assistant dashboard with InfluxDB to keep sensor history for years instead of days. Step-by-step setup and examples."
category: Home Assistant
tags: [Home Assistant, Grafana, dashboard, sensor]
image: /homeassistant/images_grafana/grafana_integration_dashboard.png
permalink: /homeassistant/homeassistant_dashboard_grafana
last_modified_at: 2026-12-29
---

# Home Assistant dashboard: Grafana integration

<a href="/homeassistant/"><img src="images/home_assistant_logo.png" style="float: right;" alt="Home Assistant logo" height="100px"></a>
<img style="float: right;margin-left:10px;margin-bottom:10px" src="images_grafana/grafana_logo.svg" height="100px" alt="Grafana logo">

Here you can find how you can integrate Grafana graphs into your Home Assistant dashboard.

<a href="../docker/images/grafana.png">
<img src="../docker/images/grafana.png" alt="Grafana graphs" width="100%" />
</a>

InfluxDB can hold data for a much longer time than the internal Home Assistant database.
For that reason, you want to compare, for example, data from last year to the current year.

Grafana and InfluxDB integrate seamlessly with each other.

It's also possible to include these graphs, via the Home Assistant iframe panel, in your own dashboard.

<img src="images_grafana/grafana_integration_dashboard.png" alt="Grafana integration in Home Assistant" height="400px" />

---

## Table of Contents
<!-- TOC -->
  * [Grafana](#grafana)
    * [Allow embedding](#allow-embedding)
    * [Create a graph link](#create-a-graph-link)
    * [Create a dashboard link](#create-a-dashboard-link)
    * [Link tips](#link-tips)
  * [Home Assistant](#home-assistant)
    * [Grafana add-on installation](#grafana-add-on-installation)
    * [Include Grafana graph](#include-grafana-graph)
    * [Conditional Grafana graph](#conditional-grafana-graph)
    * [Grafana dashboard as full view dashboard](#grafana-dashboard-as-full-view-dashboard)
<!-- TOC -->

---

## Grafana

By default, it's not possible to directly include Grafana graphs in Home Assistant.

### Allow embedding

First, you need to add an extra environment variable or setting in grafana.ini to allow rendering in an iframe.

**Via HA Grafana add-on configuration:**
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Allows Grafana to be embedded in an iframe
# Add-on configuration
env_vars:
  - name: GF_SECURITY_ALLOW_EMBEDDING
    value: "true"
{% endraw %}
```

**Or via Docker environment settings:**
```yaml
environment:
  - GF_SECURITY_ALLOW_EMBEDDING=true
```

**Or via Grafana's own grafana.ini file:**
```ini
[security]
allow_embedding = true
```

---

### Create a graph link

To include the graph in Home Assistant, you need the internal Grafana link.

Go to your graph, click on the title, and select `Share`.

<img src="images_grafana/grafana_export_single_graph.png" alt="Grafana Share graph" width="300px">

Disable the `Lock time range` option, and choose a theme.

<img src="images_grafana/grafana_share_link.png" alt="Grafana share link" width="450px">

Now, you have the graph URL to [include in HA](#include-grafana-graph)!

### Create a dashboard link

To get a full Grafana dashboard link, go to the dashboard and click on the share icon behind the dashboard title.

Disable the `Lock time range` option, and choose a theme.

<img src="images_grafana/grafana_export_dashboard.png" alt="Export Grafana dashboard" width="450px">

Now, you have the dashboard URL to [include in HA](#grafana-dashboard-as-full-view-dashboard)!

### Link tips

You can add extra parameters to the URL to change the way the data is presented.

| Parameter           | Description                    |
|---------------------|--------------------------------|
| kiosk               | Hide the option buttons        |
| from=now-1h&to=now  | Show data from the last hour            |
| from=now-24h&to=now | Show data from the last 24 hours         |
| refresh=10s         | Refresh graph every 10 seconds |

---

## Home Assistant

### Grafana add-on installation

Use this button to install Grafana as an add-on if you use the Home Assistant OS or Supervised.
Otherwise, you need to install it manually.
This is possible via [Docker](/docker/index#grafana).

<a href="https://my.home-assistant.io/redirect/supervisor_addon/?addon=a0d7b954_grafana&amp;repository_url=https%3A%2F%2Fgithub.com%2Fhassio-addons%2Frepository" rel="nofollow"><img src="https://camo.githubusercontent.com/a54868bd2c4edb2d623ab2fef3d074fe711b45c2c1cdc0fbe4dfd296faa594f8/68747470733a2f2f6d792e686f6d652d617373697374616e742e696f2f6261646765732f73757065727669736f725f6164646f6e2e737667" alt="Open this add-on in your Home Assistant instance." data-canonical-src="https://my.home-assistant.io/badges/supervisor_addon.svg" style="max-width: 100%;"></a>

### Include Grafana graph

Add a `Webpage Card` (a.k.a. `iframe`) to your dashboard with the next settings:
* Without a title
* Set the URL to http://{grafana-host}:3000/{path}?orgId=1&kiosk=tv
* Set the Aspect ratio to 100%

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Iframe card settings show a Grafana panel in kiosk mode
# dashboard element code
type: iframe
aspect_ratio: 100%
url: >-
  http://{grafana-host}:3000/{path}?orgId=1&kiosk=tv
{% endraw %}
```

<img src="images_grafana/grafana_integration.png" alt="Grafana as dashboard card" width="300px">

Now you see the Grafana graph integrated in your Home Assistant dashboard!

---

### Conditional Grafana Graph

If you only want to show the graph when it reaches a threshold, you can use the conditional card.\
First, set the condition that has to match, and then what to show. In this case `sensor.value_correct` must have value `0`.\
Then it will show the Grafana graph.

```yaml
# Dashboard card code
- type: conditional
  conditions:
    - entity: sensor.value_correct
      state: '0'
  card:
      type: iframe
      url: >-
        http://{grafana-host}:3000/{path}?orgId=1&refresh=1m&kiosk&viewPanel=11
      aspect_ratio: '4:3'
```

---

### Grafana dashboard as full View dashboard

When you're already happy with your Grafana dashboard, it's also possible to include this whole page in Home Assistant.\
To do this, follow these steps:
* Create a new View in Home Assistant, and set these settings:
  * Give it a title
  * Add an icon, for example: `mdi:chart-bell-curve-cumulative`
  * Set a preferred URL
  * Set View type: `Panel (1 card)`
* Add a `Webpage Card` (a.k.a. `iframe`) on the view with the next settings:
  * Without a title
  * Set the URL to [the Grafana dashboard](#create-a-dashboard-link)
  * Set the Aspect ratio to 100%

---

Once in a while, I need to log in to Grafana from the Home Assistant dashboard.

<img src="images_grafana/grafana_ha_login.png" alt="Grafana login" width="300px">

<br>

Good luck!

Any questions or still unclear? Please let me know where I can improve it.

---

## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/homeassistant/">
<img src="/homeassistant/images/ha_banner.png" alt="Home Assistant dashboards" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant dashboard examples</strong><p>See also my other Home Assistant tips and tricks.</p></div>
</a>
</div>