---
title: "Pi-hole: advertisement and tracking blocker"
description: "Block advertisements and tracking on your whole network with Pi-hole, a DNS based blocker."
category: Pi-hole
tags: [Pi-hole, Docker, ad blocker, DNS]
image: /pihole/images/pi-hole_logo.svg
---

# Pi-hole
*Advertisement and tracking blocker*

## Introduction

<img src="images/pi-hole_logo.svg" alt="Pi-hole" width="90px" style="margin-left:15px;float:right" />
Pi-hole is an application that validates DNS requests and allows or blocks it based on a list with "bad" domains.

This prevents seeing a lot of advertisements when your browsing but underwater it blocks also many tracking sites!
These tracking sites use your visited websites to make a profile from your browse behavior.

This is my dashboard, and as you can see in the third yellow box, more than 50% of the requested website urls are blocked!
And in total, one million domains are blocked.
You probably think I can't browse anymore because everything is blocked now,
but I almost never bump to a website that isn't loaded.
If this happened and I want to visit it, you can whitelist is forever or disable the blocking functionality for an X amount of time to visit the site.

The advantage of blocking these websites is also that the scripts and images from those websites are not downloaded
which result in faster loading of the websites.

<a href="images/stats.png">
<img src="images/stats.png" alt="blocked items" width="100%" />
</a>

Website: [https://pi-hole.net/](https://pi-hole.net/)

---

## Installation

Pi-hole is an application which can be installed on the most basic Raspberry Pi (Zero), but you can also install it direct on other Linux distros and as docker image.

### Via docker

Check the [docker-compose](https://github.com/pi-hole/docker-pi-hole/?tab=readme-ov-file#quick-start) file on the Pi-hole website with an example.

---

## Integration

### Home Assistant

Home Assistant has a [**Pi-hole** integration](https://www.home-assistant.io/integrations/pi_hole/) to receive stats from pi-hole.

[![Open your Home Assistant instance and show the app store.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=pi_home)

<!--

## Setup router

---

## Setup phones

-->

---

## AdLists

An AdList is an online page with a list of domains that will be blocked when you load this list.
You can combine multiple lists.
These are the list I use:

* https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
* https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt
* https://v.firebog.net/hosts/AdguardDNS.txt
* https://big.oisd.nl/domainswild
* https://small.oisd.nl/domainswild
* https://gist.githubusercontent.com/anudeepND/adac7982307fec6ee23605e281a57f1a/raw/5b8582b906a9497624c3f3187a49ebc23a9cf2fb/Test.txt
* https://github.com/justdomains/blocklists/raw/master/lists/adguarddns-justdomains.txt
* https://raw.githubusercontent.com/chadmayfield/my-pihole-blocklists/master/lists/pi_blocklist_porn_top1m.list
* https://phishing.army/download/phishing_army_blocklist.txt
* https://netapi.com/api2/netapi-compromised-domains.txt
* https://www.github.developerdan.com/hosts/lists/ads-and-tracking-extended.txt
* https://raw.githubusercontent.com/badmojr/1Hosts/master/Xtra/domains.txt

To **update** the list and apply them:
* Go in the menu to **Tools**;
* Select **Update Gravity**;
* Click on the big button **Update** to download the latest versions;

---

## FAQ

Q: What isn't blocked?\
A: YouTube and social media ads. These ads are provided just via the same websites as the normal content is.

Q: How will this block ads on my phone?
A: You define the IP-address of the pi-hole in your internal network router as DNS resolver. 
Now automatically your phone gets an IP-address from pi-hole and all request urls are now validated first by pi-hole to check if it should allow or block the request.