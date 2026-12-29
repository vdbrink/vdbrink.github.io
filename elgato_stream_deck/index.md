---
title: "Elgato Stream Deck for developers: shortcuts, macros and Home Assistant"
description: "How I use an Elgato Stream Deck as a software developer: programmable shortcut buttons, live info on the keys, AI agent controls and Home Assistant."
category: Projects
tags: [Stream Deck, hardware, buttons, Home Assistant, productivity, AI, desk]
image: /elgato_stream_deck/images/actions_sd_app.png
last_modified_at: 2026-10-28
---
{% capture imgBasket %}<img src="/buy/images/basket.png" alt="" style="margin-right:5px;margin-top:4px;padding-right:2px;float:left"/>{% endcapture %}

# Elgato Stream Deck

*For a software developer*

<a href="/elgato_stream_deck/images/my_sd_xl.png">
<img src="/elgato_stream_deck/images/my_sd_xl.png" alt="Elgato Stream Deck XL" width="100%">
</a>
<em style="display:block; text-align:center">It's not only programmable shortcut buttons but also information displayed on it.</em>

## Introduction

For all my years as a developer, a nice keyboard was good enough for my daily work.

I've always enjoyed creating scripts to automate tasks on my PC, phone, and at home, so this button shortcut keypad was a small step for me.
I don't know why it took me so long to find and use it myself!

For example: you can use it to **control and visualize your OS, mail, Spotify, AI agents, video 
calls, IDE, calendar, GitHub, GitLab, Home Assistant and many, many more...**

Read on to see how I use this keypad, and whether it is something you didn't know you wanted too!

Go directly to the sections about:
<div class="hp-tiles">
<a class="hp-card hp-tile" href="#what-is-a-stream-deck">
<img src="/elgato_stream_deck/images/my_sd_xl.png" alt="What is a Stream Deck?" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Intro</span><strong>What is a Stream Deck?</strong><p>A keypad with programmable LCD keys to trigger any task with one press.</p></div>
</a>
<a class="hp-card hp-tile" href="stream_deck_button_actions">
<img src="/elgato_stream_deck/images/actions_sd_app.png" alt="Downloadable button actions" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Downloads</span><strong>Downloadable buttons</strong><p>For macOS, Claude, Spotify, GitLab, Google Meet, Home Assistant, Google Mail and more.</p></div>
</a>
<a class="hp-card hp-tile" href="stream_deck_home_assistant">
<img src="/elgato_stream_deck/home_assistant/images/home-assistant_stream_deck_integration.png" alt="Home Assistant integration" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Home Assistant</span><strong>Home Assistant integration</strong><p>Control and show your lights, devices and see live sensor data on your keys.</p></div>
</a>
<a class="hp-card hp-tile" href="#stream-deck-comparison">
<img src="/elgato_stream_deck/images/products/stream_deck_xl.jpg" alt="All available Elgato models" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Models</span><strong>All available Elgato models</strong><p>Compare the Stream Deck models, from Mini to XL.</p></div>
</a>
<a class="hp-card hp-tile" href="#alternative-solutions">
<img src="/elgato_stream_deck/images/products/logi_mx_creative_console.webp" alt="Alternative solutions" loading="lazy">
<div class="hp-tile-body"><span class="hp-chip">Alternatives</span><strong>Alternative solutions</strong><p>Other keypads, like the Logitech MX Creative Console and MX Keypad.</p></div>
</a>
</div>

[//]: # (* [How to import and export actions]&#40;#import-and-export-data&#41;)

---

## Table of Contents

<!-- TOC -->
  * [What is a Stream Deck?](#what-is-a-stream-deck)
  * [My introduction with a Stream Deck](#my-introduction-with-a-stream-deck)
  * [Downloadable button actions](#downloadable-button-actions)
  * [Stream Deck models comparison](#stream-deck-models-comparison)
  * [Alternative solutions](#alternative-solutions)
    * [Logitech MX Creative Console](#logitech-mx-creative-console)
    * [Logitech MX Keypad](#logitech-mx-keypad)
    * [Codex Creator Micro](#codex-creator-micro)
  * [My advised model for a software developer](#my-advised-model-for-a-software-developer)
  * [My personal ideal model](#my-personal-ideal-model)
<!-- TOC -->

---
## What is a Stream Deck?

A Stream Deck is a kind of keyboard where you can program each button yourself. This keypad is connected via USB to your computer.
The special part is that every button has its own little LCD screen behind it, so instead of a blank key or a static icon, you see an icon, a label, a color or even a live value.
One press runs whatever you linked to that button: a keyboard shortcut, a script, multiple steps, an API call or an action from one of the many plugins.

<a href="images/my_sd_cat.jpg">
<img src="images/my_sd_cat.jpg" alt="Stream Deck as cat pillow" style="width:70%">
</a>
<em style="display:block; text-align:left">A Stream Deck also works perfectly as a pillow, according my cat.</em>

The device itself doesn't contain any OS or application, a Stream Deck application runs on the connected computer. This app does all the handling and control of the buttons.
Elgato officially supports Windows and macOS, and for Linux there is an open-source solution, OpenDeck.
You can't use it as a standalone device.

Elgato (nowadays part of Corsair) originally built it for live streamers, who need to switch scenes, mute their
microphone and fire a sound effect without ever leaving their game. But the device itself doesn't know anything about
streaming, it triggers whatever you configure, and that makes it just as useful for everybody else who repeats the same
actions all day: video editors, photographers, musicians, people in endless video calls, home automation tinkerers and software developers!

The problem it solves is that shortcuts don't scale. You can remember five or ten key combinations, but not fifty, and
half of your tools use a different combination for the same thing. On top of that a lot of daily actions aren't a
shortcut at all but a small chore: open this dashboard, run that script, join the standup, set the lights for a call.

<a href="/elgato_stream_deck/calendar/images/next_meeting_on_sd.jpg">
<img src="/elgato_stream_deck/calendar/images/next_meeting_on_sd.jpg" alt="Stream Deck buttons with live data" width="50%">
</a><br>
<em>Buttons with live data: how long your current meeting takes and when the next one is.</em>

Because each button shows what it does, you don't have to remember anything. You just look and press. And with pages and
profiles you can give every application its own set of buttons, so the same hardware turns into a different control panel depending on which app you're working in.

Elgato has different models: with additional buttons, displays and dials.

<div style="display:flex; justify-content:center; gap:15px; flex-wrap:wrap;">

<div>
<a href="#stream-deck-models-comparison">
<img src="/elgato_stream_deck/images/products/stream_deck_mini.jpg" alt="Stream Deck Mini" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">Mini</em>
</div>

<div>
<a href="#stream-deck-models-comparison">
<img src="/elgato_stream_deck/images/products/stream_deck_neo.jpg" alt="Stream Deck Neo" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">Neo</em>
</div>

<div>
<a href="#stream-deck-models-comparison">
<img src="/elgato_stream_deck/images/products/stream_deck_mk2.jpg" alt="Stream Deck MK.2" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">MK.2</em>
</div>

<div>
<a href="#stream-deck-models-comparison">
<img src="/elgato_stream_deck/images/products/stream_deck_plus.jpg" alt="Stream Deck +" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">+</em>
</div>

<div>
<a href="#stream-deck-models-comparison">
<img src="/elgato_stream_deck/images/products/stream_deck_xl.jpg" alt="Stream Deck XL" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">XL</em>
</div>

<div>
<a href="#stream-deck-models-comparison">
<img src="/elgato_stream_deck/images/products/stream_deck_plus_xl.jpg" alt="Stream Deck + XL" style="max-height:80px; width:auto;">
</a>
<em style="display:block; text-align:center">+ XL</em>
</div>

</div>

Technically a Stream Deck is one big LCD screen split into regions, so each button has its own screen section.
Each button is transparent so you can see what's displayed behind it.
Here is a YouTube video of a tear down of a Stream Deck.

[![Tear down of a Stream Deck](https://img.youtube.com/vi/rOQu9_t2zOY/0.jpg)](https://www.youtube.com/watch?v=rOQu9_t2zOY "Tear down of a Stream Deck")
<em style="display:block;">Tear down of a Stream Deck</em>

<p class="sd-back-to-top"><a href="#table-of-contents"><svg aria-label="up arrow" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4l-8 8h5v8h6v-8h5z"/></svg> table of contents</a></p>


---
## My introduction with a Stream Deck

I looked at the keypads available on the market for triggering frequently used scripts.
They connect via Bluetooth or USB and have between 3 and 32 buttons.
Some devices have an additional touch display or dial knobs.
I also found the wide range of Elgato Stream Deck devices. They are mainly used by streamers to quickly switch scenes and trigger actions during live streams, but they also work well for any other computer users.

The big advantage of these Elgato devices is that each button has its own display, which can be completely customized.
You do not have to remember what each button does.
You can also create multiple different action pages, multiplying the actions you can trigger with the same number of buttons.
I found many integrations and SDK features for building your own actions.
This makes it a cool gadget to play with.

Looking at the different models, I liked the new scissor keys on the [new MK.2 15-button version](#stream-deck-comparison),
but the [32-button version](#stream-deck-comparison) gave me more direct controls without switching between pages, so I went for this one to give it a shot!

<div style="display:flex; justify-content:center; gap:10%; flex-wrap:wrap;">
<div>
<a href="/elgato_stream_deck/images/products/stream_deck_mk2.jpg">
<img src="/elgato_stream_deck/images/products/stream_deck_mk2.jpg" alt="Stream Deck MK.2" style="max-height:200px; width:auto;">
</a>
<em style="display:block; text-align:center">Stream Deck MK.2, 15 buttons</em>
</div>
<div>
<a href="/elgato_stream_deck/images/products/stream_deck_xl.jpg">
<img src="/elgato_stream_deck/images/products/stream_deck_xl.jpg" alt="Stream Deck XL" style="max-height:200px; width:auto;">
</a>
<em style="display:block; text-align:center">Stream Deck XL, 32 buttons</em>
</div>
</div>

See the [Stream Deck comparison](#stream-deck-comparison) for all available models.

<p class="sd-back-to-top"><a href="#table-of-contents"><svg aria-label="up arrow" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4l-8 8h5v8h6v-8h5z"/></svg> table of contents</a></p>


---
## Downloadable button actions

I created a separate page with downloadable buttons for all kinds of actions and applications.

Actions for Claude, video calls, calendar items, website shortcuts, GitHub, Gmail, Home Assistant, event countdowns, etc...

<a href="stream_deck_button_actions">
Click here to go to my page with many (developers) button action examples like Claude, Spotify, Gitlab, Google Meet, Home Assistant, etc..
<img src="images/actions_sd_app.png" alt="Stream Deck config application" style="width:100%">
</a>
<em style="display:block; text-align:center">An example of how a Stream Deck button page could look.</em>

[//]: # (---)

[//]: # (## Import and Export data)

[//]: # ()
[//]: # (See the separated [import and export page]&#40;stream_deck_import_export&#41; how to import and export actions, profiles, icons etc to share, load and backup your actions.)

<p class="sd-back-to-top"><a href="#table-of-contents"><svg aria-label="up arrow" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4l-8 8h5v8h6v-8h5z"/></svg> table of contents</a></p>


---
## Stream Deck models comparison

Elgato (part of Corsair) sells a whole family of Stream Decks. They all run on the same Stream Deck software. They
mainly differ in the number of buttons, dials, and displays.

This table provides an overview of the different models. Scroll to the right to see them all.

<div id="stream-deck-comparison" class="wide-table" markdown="1">

| Stream Deck models | Mini                                                                                                                                    | Neo                                                                                                                                  | MK.2                                                                                                                                  | MK.2 Scissor Keys                                                                                                                                 | +                                                                                                                                    | XL                                                                                                                                | + XL                                                                                                                                          | Mobile                                                                                                                                                             | Modules                                                                                                                                       |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Image**          | <a href="images/products/stream_deck_mini.jpg"><img src="images/products/stream_deck_mini.jpg" alt="Stream Deck Mini" width="100%"></a> | <a href="images/products/stream_deck_neo.jpg"><img src="images/products/stream_deck_neo.jpg" alt="Stream Deck Neo" width="100%"></a> | <a href="images/products/stream_deck_mk2.jpg"><img src="images/products/stream_deck_mk2.jpg" alt="Stream Deck MK.2" width="100%"></a> | <a href="images/stream_deck_mk2_scissor.jpg"><img src="images/products/stream_deck_mk2.jpg" alt="Stream Deck MK.2 Scissor Keys" width="100%"></a> | <a href="images/products/stream_deck_plus.jpg"><img src="images/products/stream_deck_plus.jpg" alt="Stream Deck +" width="100%"></a> | <a href="images/products/stream_deck_xl.jpg"><img src="images/products/stream_deck_xl.jpg" alt="Stream Deck XL" width="100%"></a> | <a href="images/products/stream_deck_plus_xl.jpg"><img src="images/products/stream_deck_plus_xl.jpg" alt="Stream Deck + XL" width="100%"></a> | <a href="images/products/stream_deck_mobile.jpg"><img src="images/products/stream_deck_mobile.jpg" alt="Stream Deck Mobile" width="100%"></a>                      | <a href="images/products/stream_deck_module.jpg"><img src="images/products/stream_deck_module.jpg" alt="Stream Deck Module" width="100%"></a> |
| **Buttons**        | 6                                                                                                                                       | 8 + 2 touch points                                                                                                                   | 15                                                                                                                                    | 15                                                                                                                                                | 8                                                                                                                                    | 32                                                                                                                                | 36                                                                                                                                            | 15 or 32 (virtual)                                                                                                                                                 | 6 or 15                                                                                                                                       |
| **Extra display**  | No                                                                                                                                      | Yes, "info bar"                                                                                                                      | No                                                                                                                                    | No                                                                                                                                                | Yes, LCD Infobar touch strip                                                                                                         | No                                                                                                                                | Yes, LCD Infobar touch strip                                                                                                                  | n/a                                                                                                                                                                | No                                                                                                                                            |
| **Dials**          | 0                                                                                                                                       | 0                                                                                                                                    | 0                                                                                                                                     | 0                                                                                                                                                 | 4 (rotate + push)                                                                                                                    | 0                                                                                                                                 | 6 (rotate + push)                                                                                                                             | 0                                                                                                                                                                  | 0                                                                                                                                             |
| **Size (D×W×H)**   | 84 × 60 × 58 mm                                                                                                                         | 107 × 78 × 26 mm                                                                                                                     | 118 × 84 × 25 mm (without stand)                                                                                                      | 118 × 84 × 25 mm (without stand)                                                                                                                  | 140 × 138 × 110 mm                                                                                                                   | 34 × 182 × 112 mm (without stand)                                                                                                 | 205 × 147 × 175 mm                                                                                                                            | Your phone                                                                                                                                                         | Depends on the enclosure                                                                                                                      |
| **Purpose**        | Cheapest entry model, for a handful of fixed actions                                                                                    | Budget mid-range with a built-in stand, page switching via the two touch points                                                      | The classic all-rounder with the original clicky keys                                                                                 | Same board as the MK.2 but with low-travel scissor keys: quieter and softer to press                                                              | Best choice when you need analog control: volume, brightness, EQ, timeline scrubbing, light dimming                                  | Maximum direct controls without switching pages, my choice for development shortcuts                                              | The 2026 flagship, "pro control surface" for broadcast studios and editing bays                                                               | Subscription app for iOS/Android, handy to try out the software before buying hardware                                                                             | OEM/DIY boards to build the keypad into your own desk or panel                                                                                |
| **Product page**   | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-mini)                                                                               | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-neo)                                                                             | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-mk2-black)                                                                        | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-scissor-keys)                                                                                 | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-plus-black)                                                                      | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-xl)                                                                           | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-plus-xl)                                                                                  | [Elgato](https://www.elgato.com/ww/en/s/stream-deck-mobile)                                                                                                        | [Elgato](https://www.elgato.com/ww/en/p/stream-deck-module-15-keys)                                                                           |
| **Buy US**\*       | [Amazon US](https://amzn.to/4xlUk6F#ad)                                                                                                 | [Amazon US](https://amzn.to/4fOxVrA#ad)                                                                                              | [Amazon US](https://amzn.to/4xAME0z#ad)                                                                                               | [Amazon US](https://amzn.to/4h5Q3iM#ad)                                                                                                           | [Amazon US](https://amzn.to/3RrBEmN#ad)                                                                                              | [Amazon US](https://amzn.to/4ySoxvD#ad)                                                                                           | [Amazon US](https://amzn.to/4fV0q70#ad)                                                                                                       | [Android](https://play.google.com/store/apps/details?id=com.corsair.android.streamdeck) / [iOS](https://apps.apple.com/app/elgato-stream-deck-mobile/id1440014184) |                                                                                                                                               |
| **Buy NL**\*       | [Amazon](https://amzn.to/4xzqr3k#ad)                                                                                                 | [Amazon](https://amzn.to/4zRWxsG#ad)                                                                                              | [Amazon](https://amzn.to/4qUl1NF#ad)                                                                                               | [Amazon](https://amzn.to/4y5fR3K#ad)                                                                                                           | [Amazon](https://amzn.to/4gEnp6i#ad)                                                                                              | [Amazon](https://amzn.to/4gJorhG#ad)                                                                                           | [Amazon](https://amzn.to/3T5kzj4#ad)                                                                                                       | [Android](https://play.google.com/store/apps/details?id=com.corsair.android.streamdeck) / [iOS](https://apps.apple.com/app/elgato-stream-deck-mobile/id1440014184) |                                                                                                                                               |

</div>

See all these models together on this [Amazon US](https://amzn.to/4wESUUS)* or [Amazon](https://amzn.to/4yasECa)* page.

\* Links on this page may be affiliate links. You pay the normal price while supporting my blog.

<p class="sd-back-to-top"><a href="#table-of-contents"><svg aria-label="up arrow" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4l-8 8h5v8h6v-8h5z"/></svg> table of contents</a></p>


---
## Alternative solutions


### Logitech MX Creative Console

Logitech has the MX Creative Console with a 9-button keypad and a dial.
Designers are its target group.

<a href="images/products/logi_mx_creative_console.webp">
<img src="images/products/logi_mx_creative_console.webp" alt="Logitech MX Creative Console" style="width:30%">
</a>

{{imgBasket}}Logitech MX Creative Console on [Amazon](https://amzn.to/3SYOLfE#ad)

### Logitech MX Keypad

Logitech recently introduced a small 9-button keypad, also aimed at software developers.
You get a 3-month free GitHub Copilot Pro+ subscription with it.

<a href="images/products/logi_mx_keypad.webp">
<img src="images/products/logi_mx_keypad.webp" alt="Logitech MX Keypad" style="width:30%">
</a>

{{imgBasket}}Logitech MX Keypad on [Logitech.com](https://www.logitech.com/shop/p/mx-keypad)

### Codex Creator Micro

A keypad created by OpenAI, focused on the Codex AI agent.
It contains 13 mechanical switches, 1 touch sensor, 1 rotary encoder, 1 joystick and light-up keys to indicate the state of the different AI agents.

{{imgBasket}}Codex Creator Micro on [Open AI](https://openai.com/supply/co-lab/work-louder/) [out of stock]

<p class="sd-back-to-top"><a href="#table-of-contents"><svg aria-label="up arrow" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4l-8 8h5v8h6v-8h5z"/></svg> table of contents</a></p>


---
## My advised model for a software developer

The 15-button [MK.2](#stream-deck-comparison) and the 32-button [XL](#stream-deck-comparison) are the most interesting models for me as a software developer:
they have many buttons for a full set of shortcuts without switching pages to reach buttons for all kinds of apps.

<p class="sd-back-to-top"><a href="#table-of-contents"><svg aria-label="up arrow" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4l-8 8h5v8h6v-8h5z"/></svg> table of contents</a></p>


## My personal ideal model

If I could create my ideal Elgato Stream Deck, it would use the 32-button XL as its base, with the following
modifications:

* Scissor keys: silent, with a consistent click across each button.
* Matte button finish: the current buttons reflect all the light.
* A brighter backlit screen: images can look a little pale.
* A walnut-look surround for the buttons to match my other [desk accessories](/desk/office_accessories).

<br>
<a href="stream_deck_button_actions">
<img src="images/my_ideal_stream_deck.png" alt="My ideal Stream Deck" style="width:100%">
</a>
<em style="display:block; text-align:center">AI-generated image of how my ideal Stream Deck model should look.</em>

<p class="sd-back-to-top"><a href="#table-of-contents"><svg aria-label="up arrow" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4l-8 8h5v8h6v-8h5z"/></svg> table of contents</a></p>


---

I hope you got inspired, and maybe you now also see this as a product you didn't know you needed.
Or do you already have all the actions and information directly available with your normal keyboard and on your screen?\
See my [Stream Deck button actions](stream_deck_button_actions) for the ones I use on my Stream Deck like Claude, Spotify, Gitlab, Google Meet, Home Assistant, etc.
