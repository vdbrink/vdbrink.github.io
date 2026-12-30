---
title: "Orcon ventilation with Home Assistant FAQ"
description: "Short answers about controlling an Orcon mechanical ventilation system from Home Assistant: compatible models, hardware, pairing the 15RF remote and automations."
category: ESPHome
tags: [Orcon, FAQ]
image: /esphome/orcon_images/wires_connected.jpg
permalink: /esphome/orcon_mechanic_ventilation_faq
last_modified_at: 2026-12-29
faq:
  - group: "Basics"
    items:
      - q: "Can you control an Orcon ventilation system from Home Assistant?"
        a: "Yes, you can control an Orcon ventilation system from Home Assistant with an original Orcon 15RF remote connected to an ESP8266 board with ESPHome. The ESP board presses the buttons of the remote electronically, and Home Assistant controls the ESP board over WiFi."
      - q: "Which Orcon models work with this solution?"
        a: "This solution works with all Orcon models that support the 15RF remote: Compact-10RHB, MPV-10WRB, MVS-15R, MVS-15RH, MVS-15RHB, MVS-5RHBP, HRC-300/400-15BRH, HRC-300/400BRPH-15, HRC-220/225-15BR, HRC-300/400/500, HRC-425/570 and HRC-350/450."
      - q: "Do you have to open or modify the Orcon ventilation unit?"
        a: "No, you do not have to open or modify the Orcon ventilation unit, only the remote is connected to the ESP board. The ventilation unit itself stays unchanged, because the remote still sends the normal wireless signal."
      - q: "Can you still use the normal Orcon remote?"
        a: "Yes, you can still use the normal Orcon remote if you use an extra 15RF remote for the ESP board. Your existing remote stays paired and keeps working next to it."
  - group: "Hardware and wiring"
    items:
      - q: "Which hardware do you need to make an Orcon ventilation smart?"
        a: "To make an Orcon ventilation system smart, you need an Orcon 15RF remote, an ESP8266 NodeMCU v3 or comparable board, an 8 pins flat cable and adapter with 1 mm pitch, Dupont wires, and a USB cable with a 5V adapter. See the [hardware list with shop links](/esphome/orcon_mechanic_ventilation#required-hardware)."
      - q: "Do you need to solder to connect the Orcon remote to the ESP board?"
        a: "No, you can connect the Orcon remote to the ESP board without soldering. You unplug the flat cable of the touchpad from the remote and connect the remote to the ESP board with a flat cable, an adapter and Dupont wires. Choose an adapter with pin headers."
      - q: "Which flat cable fits the Orcon 15RF remote?"
        a: "The Orcon 15RF remote needs a flat cable with 8 pins and 1 mm pitch. The 0.5 mm version does not fit. The adapter also needs 8 pins and 1 mm pitch."
      - q: "How is the Orcon 15RF remote connected to the ESP8266?"
        a: "In my setup the ground of the Orcon 15RF remote goes to pin G of the ESP8266, automatic to D1, mode 1 to D2, mode 2 to D5 and mode 3 to D6. The pin order of the adapter can be reversed, so check it first. See the [wiring table and photos](/esphome/orcon_mechanic_ventilation#connect-the-15rf-remote-to-the-esp)."
      - q: "Do you need to buy an extra Orcon remote?"
        a: "No, you do not need an extra Orcon remote, you can also connect your existing 15RF remote to the ESP board, but then you can no longer use its buttons by hand. With an extra remote you keep the normal one for daily use."
      - q: "Does the remote still need its battery?"
        a: "In my setup the Orcon remote still runs on its own 3V CR2032 battery. You can also power it from the ESP board, which can provide the required 3V, but I have not done that yet."
  - group: "Setup and pairing"
    items:
      - q: "How do you pair an extra Orcon 15RF remote?"
        a: "To pair an extra Orcon 15RF remote, turn the power of the ventilation system off and on again. It is then in pairing mode for 3 minutes. Press the auto and 1 buttons on the remote at the same time. When the LED blinks green and red, the remote is paired. Do this before you unplug the touchpad."
      - q: "Do you need MQTT to control the Orcon?"
        a: "No, you do not need MQTT to control the Orcon. Home Assistant can control the ESP board directly through the ESPHome integration. MQTT is optional, and useful to control it from other software such as Node-RED."
      - q: "Why does the ESP8266 not connect to WiFi?"
        a: "The ESP8266 only supports 2.4 GHz WiFi. If your 2.4 GHz and 5 GHz networks have the same name, the connection can fail. Give both networks a different name, or turn off 5 GHz temporarily to test it."
      - q: "Does the remote stay paired after you unplug the touchpad?"
        a: "Yes, the Orcon remote stays paired after you unplug the touchpad cable. Pair the remote first with its own touchpad, then connect it to the ESP board."
      - q: "How do you add the ESP board to Home Assistant?"
        a: "Home Assistant usually discovers the ESP board of the Orcon remote automatically. If not, add the ESPHome integration and enter the IP address of the board, with the default port 6053. See [test if it works](/esphome/orcon_mechanic_ventilation#test-if-it-works)."
      - q: "How do you test if the connection works?"
        a: "To test the connection with the Orcon, turn on the Mode 3 switch in Home Assistant and listen if the ventilation speeds up. With MQTT you can send an empty message to the topic `orcon_mcu/mode_3`."
      - q: "Can you use the timer and away buttons too?"
        a: "In my setup the timer and away buttons of the Orcon remote do not work, I did not connect them because I do not use them. In my code the away and timer commands turn on the automatic mode. The buttons are available on pins 3 and 5 of the adapter, and the remote has timer modes of 15, 30 and 60 minutes."
  - group: "Ventilation mode and automations"
    items:
      - q: "Can Home Assistant show the current mode of the Orcon?"
        a: "Home Assistant cannot read the current mode of the Orcon through the remote, because that only sends commands. You can estimate the mode from the power consumption with a smart socket that measures power. This only works if the system has a normal power plug, not a Perilex plug."
      - q: "How do you turn on the ventilation automatically when showering?"
        a: "To turn on the Orcon ventilation automatically when showering, place a humidity sensor in the bathroom and turn on the ventilation when the humidity gets above 70%. To turn it off, compare it with a sensor outside the bathroom, for example when the difference is less than 7%. A fixed value may never be reached in autumn."
      - q: "Which sensors can control the ventilation?"
        a: "You can control the Orcon ventilation with [temperature and humidity sensors](/buy/zigbee_temperature_sensor) in the bathroom and the cooker hood, a [CO2 sensor](/esphome/co2_senseair_s8_sensor) or a [VOC sensor](/buy/zigbee_air_quality_sensor). I use temperature and humidity sensors. See the [triggers and Node-RED flow](/esphome/orcon_mechanic_ventilation#triggers)."
      - q: "How much power does each ventilation mode use?"
        a: "On my Orcon MVS-15 I measured 1 to 7 watts in mode 1, 8 to 12 watts in mode 2 and 44 to 48 watts in mode 3. Measure your own system, because other models can differ. See [read the current mode](/esphome/orcon_mechanic_ventilation#read-the-current-mode)."
      - q: "When does the ventilation turn off automatically?"
        a: "My Orcon automation turns the ventilation off when all checks are met. It checks every 15 minutes if the humidity is below 70%, the difference with a reference sensor is less than 7% and the temperature is below 26 degrees, in both the bathroom and the cooker hood. The dryer must also be off. See the [flow description](/esphome/orcon_mechanic_ventilation#flow-description)."
      - q: "Can you still turn on the ventilation manually when it is automated?"
        a: "Yes, you can still turn on the Orcon manually. My flow leaves the ventilation on for at least 10 minutes after a manual start. After that, it turns off when all the other checks are met."
      - q: "Where do you place the humidity sensor in the bathroom?"
        a: "I placed the humidity sensor in the extraction tube right above the shower, with the measuring hole pointing up. A second sensor outside the bathroom is the reference."
      - q: "Do you need Node-RED for the automations?"
        a: "No, you do not need Node-RED to automate the Orcon, you can also build the flows as Home Assistant automations. I use Node-RED for my own flows. I only have a ready-made flow for Node-RED."
  - group: "Dashboard"
    items:
      - q: "Is there a Home Assistant dashboard card for the Orcon?"
        a: "Yes, I made three Home Assistant dashboard designs for the Orcon, with YAML code to copy: standard buttons, a black panel and a photo of the original remote. See the [dashboard remotes](/esphome/orcon_mechanic_ventilation#home-assistant-dashboard-remotes)."
      - q: "Which dashboard design shows the current mode?"
        a: "The standard buttons and the black panel show the current mode of the Orcon with a colored icon. The photo of the original remote does not show it."
  - group: "Alternatives"
    items:
      - q: "Can you copy the signal of the Orcon remote with an RF transmitter?"
        a: "Simply recording and resending the signal of the Orcon remote did not work for me. The remote uses the two-way Honeywell Ramses II protocol on 868.3 MHz. There are now open implementations of this protocol, but I haven't tested them."
      - q: "Can you control the Orcon motor directly?"
        a: "Yes, other projects control the Orcon motor with a 0-10V PWM dimmer, such as the [OrconWifiController](https://github.com/hubertjanhickinson/OrconWifiController). I haven't tested this myself."
---

# Orcon ventilation with Home Assistant FAQ

<div style="float:right; margin-left:20px; max-width:220px">
<a href="/esphome/orcon_images/wires_connected.jpg">
<img src="/esphome/orcon_images/wires_connected.jpg" width="100%" alt="Orcon 15RF remote connected to an ESP8266 board">
</a>
<em style="display:block; text-align:center">the Orcon 15RF remote connected to the ESP8266</em>
</div>

**You can control an Orcon mechanical ventilation system from Home Assistant by connecting an original Orcon 15RF remote to an ESP8266 board with ESPHome. The ventilation unit itself doesn't need to be modified.**

Here you find short answers to common questions about this project. The full guide with photos, code and dashboard examples is on the [Orcon ventilation page](/esphome/orcon_mechanic_ventilation).

---
## Project overview

| Topic              | Answer                                                    |
|:-------------------|:----------------------------------------------------------|
| Controller         | ESP8266 NodeMCU v3 or comparable, with ESPHome            |
| Remote             | Original Orcon 15RF                                       |
| Connected buttons  | Automatic, mode 1, mode 2 and mode 3                      |
| Connection         | WiFi, via the Home Assistant API or MQTT                  |
| Soldering          | Not needed                                                |
| Pairing            | Press auto and 1 within 3 minutes after a power cycle     |
| Current mode       | Only with an extra smart socket that measures power       |

{% include faq.html %}

---
## Related articles

<div class="hp-tiles hp-options hp-full">
<a class="hp-card hp-tile" href="/esphome/orcon_mechanic_ventilation">
<img src="/esphome/orcon_images/orcon_compact_10rhb_esp_controlled.jpg" alt="Orcon ventilation system controlled by an ESP board" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">ESPHome</span><strong>Control an Orcon ventilation system</strong><p>The full guide with the hardware, wiring, ESPHome code and dashboards.</p></div>
</a>
<a class="hp-card hp-tile" href="/esphome/co2_senseair_s8_sensor">
<img src="/esphome/images_co2/case_fit_co2_sensor.jpg" alt="DIY CO2 sensor based on the SenseAir S8" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">CO2 sensor</span><strong>SenseAir S8 CO2 sensor</strong><p>Build your own CO2 sensor, for example to control the ventilation.</p></div>
</a>
</div>
