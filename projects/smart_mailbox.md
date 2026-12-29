--- 
title: "Smart traditional mailbox"
description: "Make your traditional mailbox smart with Zigbee contact sensors and get a Home Assistant notification when mail or a package is delivered at your door."
category: Projects
tags: [mailbox, sensor, contact sensor, Mushroom, Home Assistant, Zigbee, automation, DIY]
image: /projects/images_mailbox/sensor_in_mailbox.jpg
permalink: /projects/smart_mailbox
last_modified_at: 2026-04-29
---

# Smart traditional mailbox
*Build with a contact sensor*

## Introduction

<img src="images_mailbox/traditional_mailbox.png" alt="mailbox" height="100px" style="margin-left:15px;float: right;"/>
A physical (snail)mail notification was one of the first projects I realized.
I lived in an apartment and had to go a few stairs down to check if there was mail or a package delivered.
Sometimes you're waiting for a letter or package and want to know as soon as possible that it's delivered.
<br>
<br>
Here you can read how I've made different mail- and package boxes smart.
<br>
<br>

<img src="/projects/images_mailbox/mailbox_contact_sensor.jpg" alt="other smart mailbox" height="100px"/>
<img src="/ideas/images/mailbox.jpg" alt="smart mailbox" height="100px"/>
<img src="./images_allux-600/final-result.jpg" height="100px" alt="package box"/>

---
## Table of Contents
<!-- TOC -->
  * [My solution](#my-solution)
  * [Automations](#automations)
  * [Mailbox types](#mailbox-types)
    * [Mailbox](#mailbox)
    * [Letterbox flap](#letterbox-flap)
    * [Package box](#package-box)
  * [Alternative solutions](#alternative-solutions)
    * [Leak sensor](#leak-sensor)
    * [Vibration sensor](#vibration-sensor)
    * [Long range protocols](#long-range-protocols)
    * [Camera](#camera)
  * [Home Assistant](#home-assistant)
    * [Mailbox contact last time changed](#mailbox-contact-last-time-changed)
    * [Timer when the last time mail was delivered](#timer-when-the-last-time-mail-was-delivered)
    * [Conditional message for two minutes](#conditional-message-for-two-minutes)
    * [Mushroom icon to indicate there is a package delivered](#mushroom-icon-to-indicate-there-is-a-package-delivered)
<!-- TOC -->

> **_NOTE:_** Links on this page can be affiliate links.

---

## My solution

I wanted first to see IF AND WHAT was delivered in my mailbox, so I used a Raspberry Pi Zero with camera 
and took every few minutes a photo and compare it with the previous one.
When the photo was totally different compared to the previous photo, mail was delivered and the photo was sent to my phone.
When I emptied the mailbox, the photo was again different compared to the previous one, but it was the same compared to a reference photo of an empty mailbox.
This marked the mailbox as empty again!\
This worked well, but the only downside was that I had no main power supply nearby that mailbox.
I tried with a large battery pack and the use of deep sleep of the board, but still the battery was within less than two weeks empty.
Changing every two weeks the battery wasn't a suitable solution.

I decided to make it less smart and use my already existing Zigbee network to place a contact sensor inside the mailbox to detect if the flap was opened. 
Less smart, but this battery lasts for way much longer!

<a href="/projects/images_mailbox/mailbox_contact_sensor.jpg">
<img src="/projects/images_mailbox/mailbox_contact_sensor.jpg" alt="mailbox" height="100px"/>
</a>

---

## Automations

When you automate your mailbox, there are different automations possible:

* Notification on your phone when mail is delivered.
  * Detection: if the contact changes from true to false.
    <img alt="Phone notification: you've got mail" src="images_mailbox/youve_got_mail_notification.jpg" width="350px" />
* Notification on your smart speaker when mail is delivered.
* Notification if mail is sticking out of the mailbox. 
  * Detection: the flap is opened but still not closed after a few seconds.
* Show the time since the mail was delivered.

<br>

For mailboxes with a locked door to get the mail out of it, some extra automations are possible:

* Set the status `Mail delivered` which can be used to show as status icon on your dashboard.
* Reset the `Mail delivered` status when the mailbox door is opened.

---
### Reed contact sensor

I only use reed contact sensors, this is how they work:\
<a href="images_mailbox/reedcontact.jpg"><img src="images_mailbox/reedcontact.jpg" alt="reed contact" height="200px"/></a>

By default, the magnet is placed close by the sensor so the two metals touch each other in the reed-contact and the circuit is closed.
When the mail man opens the flap, the magnet gets too far away and the reed-contact state changes to open, which triggers the change to the contact sensor.

For all mailboxes, I used the Zigbee [Aqara contact sensor](/buy/zigbee_contact_sensor), they have a good range,
long battery life and compact size.

---
## Mailbox types

Over the years, I converted several mailboxes into a smart mailbox.

### Mailbox

I had a metal mailbox; even though it was made of (thin) metal, the Zigbee signal could go through it.
There was no Faraday-cage effect blocking the signal, which I was afraid might be the case.

I added a contact sensor on the inside of the mailbox and a magnet on the flap.
Instead of the default magnet provided by the sensor, I glued two strong normal magnets to the flap.
Those are also in the same color and the flap almost close as normal.
So those are not noticeable when you stand in front of it or when you open it.
When the flap was closed, the magnets are strong enough to trigger the reed sensor on the inside of the mailbox.

<a href="/ideas/images/mailbox.jpg"><img src="/ideas/images/mailbox.jpg" alt="mailbox" height="200px"/></a>

---

### Letterbox flap

For my letterbox, I used the regular sensor's magnet and connected it to the flap.
The sensor is small and on one side of the opening. 
It's a wide letterbox, so still all letters fit easily through it.

<a href="/projects/images_mailbox/mailbox_contact_sensor.jpg">
<img src="/projects/images_mailbox/mailbox_contact_sensor.jpg" alt="mailbox" height="200px"/>
</a>

**Alternatives**

When your mailbox flap opens to the inside you can use the contact sensor like this:\
<a href="images_mailbox/mailbox_open_inside.jpg" target="_blank">
<img src="images_mailbox/mailbox_open_inside.jpg" alt="mailbox open to inside" height="100px" /></a>

As another alternative, you can also (ab)use a [leak sensor with a probe](/buy/zigbee_leak_sensor) if you don't want the sensor to block a part of the opening.
Now you place the sensor inside your house and only the wire is required to be inside the opening, 
and when the flap is closed they need to be make contact to a metal plate (magnet is also metal) to let the circuit make a closed connection so the sensor knows the flap is closed.
You need to use a custom template to define the mailbox is closed (and it doesn't show as "leak detected").

<a href="/buy/zigbee_leak_sensor" target="_blank">
<img src="/buy/images_zigbee/leak_sensor.webp" alt="leak sensor" height="150px" /></a>

Or solder wires to a contact sensor yourself to only have those two wires inside your mailbox.
I have a [separate page](/zigbee/zigbee_water_leak_sensor) on how I did this for a DIY leak sensor based on a contact sensor.

<a href="/zigbee/zigbee_water_leak_sensor" target="_blank">
<img src="/zigbee/images_leak/leak_sensor_assemblage.jpg" alt="leak sensor" height="150px" /></a>

---

### Package box

For bigger packages, I also have a package box next to my front door.
You can read a large blog post how I installed it in [Packages mailbox - Allux 600](/projects/packages-mailbox-allux-600).

By default, it wasn't smart at all, but by adding two contact sensors it's now much smarter.
It knows when a package is delivered, and it knows when the door is opened to remove the packages out of it.
I assume now no package is still there after this door was opened and closed. 
I show this state on my dashboard.

This is how the Allux 600 looks from the outside.
I added an extra sticker on top of it to get some extra attention from delivery companies to let them know they can put the package over here.

<a href="./images_allux-600/final-result.jpg">
<img src="./images_allux-600/final-result.jpg" height="350px" alt="smart package box"/>
</a>

When you open the top lid, another metal plate on the inside comes up to prevent people from stealing packages,
and this is the part where the package will lie.\
I placed a contact sensor here, inside where it's also dry, in the middle of the package box.
This gets triggered when the lid is opened.

<a href="images_allux-600/lid_open_contact_sensor.jpg">
<img src="images_allux-600/lid_open_contact_sensor.jpg" height="250px" alt="lid opened" />
</a>

The second contact sensor is placed in the front door. 
When the front door (in the package box) is opened with the key, this contact breaks, and a trigger is sent by this other sensor.
Now you "know" no package is in the box anymore.

<a href="images_allux-600/front_door_contact_sensor.jpg" height="250px">
<img src="images_allux-600/front_door_contact_sensor.jpg" height="250px" alt="package box emptied" />
</a>

<br>

---

## Alternative solutions

I use Zigbee contact sensors, but there are more solutions to detect if there is mail.

### Leak sensor

A [leak sensor](/buy/zigbee_leak_sensor) with a probe, you can place and hide it a bit further away from the flap opening.
As long as the contacts make contact to a metal plate when the mailbox flap is closed.

<a href="/buy/zigbee_leak_sensor" target="_blank">
<img src="/buy/images_zigbee/leak_sensor.webp" alt="leak sensor" height="150px" /></a>

### Vibration sensor

A [vibration sensor](/buy/zigbee_vibration_sensor) can detect changes in x/y/z directions.
This can be attached to a flap which opens when mail is delivered.

### Long range protocols

<img src="/images/z-wave_logo.svg" alt="Z Wave" height="60px" style="margin-left:15px;float: right;"/>
In some cases, Zigbee doesn't have the range to reach your mailbox because you live on a high floor in an apartment or have a very long driveway.

Then you can use these protocols which support longer ranges:
* [Z-Wave Long Range](https://z-wavealliance.org/z-wave-long-range-technology/), up to 2.4 km (1.5 mi)
  * Nabu Casa created their own Z-Wave Long Range adapter, the [Home Assistant Connect ZWA-2](https://www.home-assistant.io/connect/zwa-2)
* [Long Range aka LoRa](https://en.wikipedia.org/wiki/LoRa), up to 10 km (6.1 mi)

### Camera

It is also possible to point a camera outside at your mailbox and with AI analyze the detected person or bus if it's someone from the mail- or package delivery. 

<br>

---

## Home Assistant

On a Home Assistant dashboard you can show different mail delivered statuses.

### Mailbox contact last time changed

Show as secondary information when the last time was that the status of the mailbox contact was changed and show the current status.

<img alt="Home Assistant time as secondary information" src="images_mailbox/home_assistant_time_secondary.png" width="400px" />

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Entities card with the mailbox contact, showing the time it last changed
# Dashboard entities card
type: entities
entities:
  - entity: binary_sensor.contact_mailbox_contact
    name: mailbox
    secondary_info: last-changed  
{% endraw %}
```
### Timer when the last time mail was delivered

Show the passed time since the last time the mailbox flap was opened.

<img src="images_mailbox/home_assistant_time_helper.png" width="400px" alt="home assistant helper time passed" />

First, you need to create a new sensor.
This can be defined in the `configuration.yaml` or as Helper in Home Assistant itself.
With this code it will create a new sensor called `sensor.mailbox_timer`.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor with the time passed since the mailbox flap was opened
# configuration.yaml
template:
  - sensor:
      - name: "Mailbox timer"
        unique_id: mailbox_timer
        icon: mdi:clock-outline
        state: >
          {{ relative_time(states.binary_sensor.contact_mailbox_contact.last_changed) }}
{% endraw %}
```

This timer can now be used on the dashboard.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Entities card with the mailbox timer sensor, showing the time since mail was last delivered
# Dashboard entities card
type: entities
entities:
  - entity: sensor.mailbox_timer
    name: mailbox
{% endraw %}
```

### Conditional message for two minutes

If you want to show a temporary message on your dashboard that mail is delivered, 
you can create a new sensor which is `true` for (in my case) two minutes which can be used as condition to show if mail is delivered.

The custom sensor template:
```yaml
{% raw %}
# Source code by vdbrink.github.io
# Template sensor which is on for two minutes after the mailbox contact changed
# configuration.yaml
template:
  - binary_sensor:
      - name: "Mail recently changed"
        unique_id: mail_recently_changed
        icon: mdi:radar
        state: >
          {{ (now() - states.binary_sensor.contact_mailbox_contact.last_changed).total_seconds() < 120 }}
{% endraw %}
```

The dashboard condition [binary_sensor.mailbox_recently_changed](/homeassistant/homeassistant_templates#mail-delivered-in-the-last-30-minutes):
```yaml
{% raw %}
type: entities
entities:
    - type: conditional
    conditions:
      - entity: binary_sensor.mailbox_recently_changed
        state: "on"
    card:
      type: entities
      entities:
        - entity: sensor.mailbox1_timer
{% endraw %}
```

### Mushroom icon to indicate there is a package delivered

Show an icon on your dashboard to indicate the package box is filled.

<img src="images_allux-600/automation_ha_mushroom_icon.jpg" height="75px" alt="Icon to indicate the package box is filled"/>

With a [custom binary sensor](/projects/packages-mailbox-allux-600#home-assistant), 
now the conditional card can be used to show only the package icon IF there is a package inside the package box.

If the `binary_sensor.packagebox` has the state `on` THEN show the orange package icon.

```yaml
{% raw %}
# Source code by vdbrink.github.io
# Conditional Mushroom chip hich only shows when the package box sensor is on
# Dashboard conditional Mushroom card
type: conditional
conditions:
  - entity: binary_sensor.packagebox
    state: "on"
chip:
  type: template
  icon_color: orange
  icon: mdi:package-variant
  entity: binary_sensor.packagebox
  content: ""
{% endraw %}
```
<br>

For more Mushroom cards examples, see also my [Mushroom card](/homeassistant/homeassistant_dashboard_card_mushroom) page.

---

See my [Allux 600 package box project](/projects/packages-mailbox-allux-600#home-assistant) page how I created also other dashboard elements for my package box.

<img src="images_allux-600/automation_ha_conditional_message.jpg" width="400px" alt="message to indicate the package box is filled"/>

---

I hope you can use this for your own smart mailbox!

---

See also my other [Home Automation - Ideas](ideas/home_automation_ideas) page.