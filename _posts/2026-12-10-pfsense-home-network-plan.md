---
title: "Project plan: pfSense home network on a Topton N150"
date: 2026-12-10
categories: [Home Network]
tags: [pfsense, firewall, vlans, networking]
---

## The goal

Replace my ISP gateway's router with a real firewall I control: pfSense on
dedicated hardware, with VLANs separating trusted devices, IoT gadgets, and
guests. This is the same segmentation thinking I study for Network+ and
Security+, applied to my own house.

## The hardware

| Role | Device |
|---|---|
| Firewall / router | Topton N150 mini PC running pfSense |
| ISP gateway | Xfinity XB8 (to be put in bridge mode) |
| Switch | TP-Link TL-SG108E 8-port gigabit Easy Smart switch |
| Access point | TP-Link TL-WA801N today (2.4 GHz only — the bottleneck); replacement being evaluated |

## The plan

1. **Bench-build pfSense first.** Install and configure the N150 off to the
   side, get comfortable with the interface, and only then cut the house over.
2. **Bridge the XB8** so pfSense gets the public IP and does all the routing.
3. **Design the VLANs** before creating them: trusted LAN, IoT, guest, and
   lab — with firewall rules that default to deny between them.
4. **Replace the access point** with something that supports multiple SSIDs
   mapped to VLANs, so Wi-Fi clients land in the right segment.
5. **Document as I go** — diagram, screenshots (sanitized), and every
   mistake.

## What I'll write up next

- The pfSense install and first-boot configuration
- The VLAN design and firewall rule set, with the diagram
- The access point decision and install
- Speed tests and lessons learned after cutover

<!-- TODO: add network diagram image here once drawn (draw.io export).
     Remember: no public IPs, credentials, or account numbers in screenshots. -->
