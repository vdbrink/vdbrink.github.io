---
title: "DIY Zigbee chair occupancy sensor FAQ"
description: "Short answers about the DIY Zigbee chair occupancy sensor: how it works, which parts you need, wiring without soldering, Home Assistant and automations."
category: Zigbee
tags: [FAQ]
image: /zigbee/images_chair/pillow_with_sensor_og.jpg
permalink: /zigbee/zigbee_chair_occupancy_sensor_faq
last_modified_at: 2026-12-29
faq:
  - group: "Basics"
    items:
      - q: "What is a chair occupancy sensor?"
        a: "A chair occupancy sensor detects if someone is sitting on a chair. You can use it in your smart home to turn on the [desk light](/buy/zigbee_lights), monitor or heater when you sit down, and turn them off when you leave."
      - q: "How does the DIY Zigbee chair occupancy sensor work?"
        a: "A [car seat pressure sensor](/buy/esphome_diy#pressure-sensor) in the chair closes an electrical circuit when you sit on it. It is wired to a Zigbee [leak sensor](/buy/zigbee_leak_sensor) or [contact sensor](/buy/zigbee_contact_sensor), which sends the change to your smart home."
      - q: "Is a chair sensor better than a motion sensor at a desk?"
        a: "Yes, a chair sensor is better than a motion sensor to detect if you are sitting at your desk. A [motion sensor](/buy/zigbee_motion_sensor) can miss you when you sit still, while the chair sensor keeps reporting that the chair is occupied. In [my comparison graph](/zigbee/zigbee_chair_occupancy_sensor#total-time-in-a-bar) the chair sensor was much more reliable."
      - q: "What is the difference between a chair sensor and a presence sensor?"
        a: "A chair sensor only detects if the chair is occupied, a [presence sensor](/buy/zigbee_presence_sensor) covers a wider area. A presence sensor can also react to animals or a blowing fan, and is more expensive."
      - q: "Can you buy a ready-made Zigbee chair sensor?"
        a: "Yes, you can buy ready-made [Zigbee pressure mat sensors](/buy/zigbee_pressure_sensor), but they are much more expensive than a DIY chair sensor. I haven't tested one myself."
  - group: "Parts and wiring"
    items:
      - q: "Which parts do you need for a DIY chair occupancy sensor?"
        a: "A DIY chair occupancy sensor needs two parts: a [car seat pressure sensor](/buy/esphome_diy#pressure-sensor) and a Zigbee [water leak sensor](/buy/zigbee_leak_sensor) or [contact sensor](/buy/zigbee_contact_sensor). Depending on the sensor, you also need [cable clips](/buy/esphome_diy#cable-connectors) or a soldering iron. See the [required hardware](/zigbee/zigbee_chair_occupancy_sensor#required-hardware) with shop links."
      - q: "Can you make a chair sensor without soldering?"
        a: "Yes, you can build a chair sensor without soldering by using a water leak sensor. On the [Aqara water leak sensor](/buy/zigbee_leak_sensor) you wrap the two wires of the pressure sensor around the screws on the back and tighten them. Other leak sensors with external contact points can be connected with [cable clips](/buy/esphome_diy#cable-connectors)."
      - q: "Which Zigbee sensor is best for a chair occupancy sensor?"
        a: "For a chair occupancy sensor I prefer the [Aqara water leak sensor](/buy/zigbee_leak_sensor), because it is the easiest option and needs no soldering. A [contact sensor](/buy/zigbee_contact_sensor) is mostly cheaper, but you have to solder the wires."
      - q: "How do you connect a pressure sensor to a contact sensor?"
        a: "To connect a pressure sensor to a contact sensor, open the [contact sensor](/buy/zigbee_contact_sensor) and solder the two wires of the pressure sensor to both sides of the reed contact. You can leave the reed contact in place, as long as there is no magnet nearby. See the [wiring steps with photos](/zigbee/zigbee_chair_occupancy_sensor#wire-contact)."
      - q: "Does it matter which wire of the pressure sensor goes where?"
        a: "No, it does not matter which wire of the pressure sensor goes where. It only closes a circuit, so you can swap the two wires."
      - q: "Can you connect two pressure sensors to one Zigbee sensor?"
        a: "Yes, you can use two pressure sensors with one Zigbee sensor. Connect both [pressure sensors](/buy/esphome_diy#pressure-sensor) to the same two contacts. This way you cover more space with one Zigbee sensor."
      - q: "Does it also work with WiFi or another protocol instead of Zigbee?"
        a: "Yes, a DIY chair sensor also works with other protocols than Zigbee, because the pressure sensor only closes a circuit. You can use a [leak sensor](/buy/zigbee_leak_sensor) or [contact sensor](/buy/zigbee_contact_sensor) with Zigbee, WiFi, Z-Wave, Thread (Matter) or Bluetooth, as long as it has metal contact points or a reed contact to connect the wires to. You can also connect the pressure sensor directly to an ESP board with [ESPHome](/esphome/), which uses WiFi. I only use the Zigbee version myself."
  - group: "Placement"
    items:
      - q: "Where do you place the pressure sensor in a chair?"
        a: "Place the pressure sensor inside a pillow on the chair, or inside the seat itself if you can zip it open."
      - q: "Can you use the sensor to detect if someone is in bed?"
        a: "Yes, you can place the pressure sensor under the mattress to detect if someone is in bed, but it only works if there is enough pressure through the mattress."
      - q: "Where else can you use a pressure sensor?"
        a: "You can also use a pressure sensor in a couch, under a mat on the floor, or in a cat or dog basket to see how long your pet is lying there."
  - group: "Home Assistant and automations"
    items:
      - q: "Does the chair occupancy sensor work with Home Assistant?"
        a: "Yes, the chair occupancy sensor works with Home Assistant. After pairing it with your Zigbee network, it shows up as a regular contact or leak sensor. With a template you can turn it into a chair sensor with its own name and icon."
      - q: "Why does the chair sensor show the opposite state in Home Assistant?"
        a: "A chair sensor based on a contact sensor shows the opposite state, because the default contact status is the opposite of what you need for a chair. A small template sensor in Home Assistant inverts it, see the [YAML code](/zigbee/zigbee_chair_occupancy_sensor#create-a-new-custom-chair-sensor)."
      - q: "How do you track how long you sit at your desk each day?"
        a: "Track how long you sit at your desk with the history stats integration in Home Assistant. It counts how long the chair sensor has been on since midnight. See the [occupancy time sensor](/zigbee/zigbee_chair_occupancy_sensor#occupancy-time-sensor)."
      - q: "What can you automate with a chair occupancy sensor?"
        a: "With a chair occupancy sensor you can power up the monitor, desk light, charger and heater with a [smart socket](/buy/zigbee_smart_socket) when you sit down, and shut everything down when you have been away for a while. You can also get a reminder to stand up and take a break. See [all the ideas](/zigbee/zigbee_chair_occupancy_sensor#what-you-can-automate)."
---

# DIY Zigbee chair occupancy sensor FAQ

<div style="float:right; margin-left:20px; max-width:220px">
<a href="/zigbee/images_chair/pillow_with_sensor.jpg">
<img src="/zigbee/images_chair/pillow_with_sensor.jpg" width="100%" alt="Chair pillow with a DIY Zigbee occupancy sensor">
</a>
<em style="display:block; text-align:center">pillow with the pressure sensor and the Zigbee sensor</em>
</div>

**A DIY Zigbee chair occupancy sensor is a car seat pressure sensor connected to a Zigbee leak or contact sensor. It detects if someone is sitting on a chair, also when they sit still, and works with Home Assistant.**

Here you find short answers to common questions about this sensor. I use it every day in my home office. The full build guide with photos, shop links and code is on the [chair occupancy sensor page](/zigbee/zigbee_chair_occupancy_sensor).

---
## Sensor options compared

|                    | Aqara water leak sensor          | Other leak sensor            | Contact sensor                    |
|:-------------------|:---------------------------------|:-----------------------------|:----------------------------------|
| Soldering          | No                               | No                           | Yes                               |
| Connect the wires  | Around the screws on the back    | With cable clips             | Soldered to the reed contact      |
| Good to know       | My preferred, the easiest option | Has external contact points  | Mostly cheaper than a leak sensor |

{% include faq.html %}

---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/zigbee/zigbee_chair_occupancy_sensor">
<img src="/zigbee/images_chair/pillow_with_sensor_og.jpg" alt="DIY Zigbee chair occupancy sensor" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Zigbee</span><strong>DIY Zigbee chair occupancy sensor</strong><p>The full build guide with the hardware, wiring photos and Home Assistant code.</p></div>
</a>
<a class="hp-card hp-tile" href="/desk/desk_setup_hardware">
<img src="/desk/images/desk_t1.jpg" alt="Home office desk setup hardware" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home office</span><strong>Desk setup hardware</strong><p>The home office where I use this sensor.</p></div>
</a>
</div>
