---
title: "Project log: turning a 2012 Mac mini into a Linux lab"
date: 2026-12-10
categories: [Home Lab]
tags: [linux, almalinux, proxmox, virtualization, ansible]
---

## The hardware

A late-2012 Mac mini — Intel Core i5, 16 GB of RAM, 500 GB drive — that used
to run macOS Catalina. It's being retired from Mac duty and rebuilt as a
dedicated Linux lab host. I'm comfortable erasing macOS entirely; this
machine's job now is to host virtual machines I can break and rebuild.

## Where it stands

- **Distro choice:** I started with RHEL 9, then moved to AlmaLinux. One
  catch worth documenting: this CPU is old enough that it lacks instructions
  the standard AlmaLinux 10 / RHEL 10 builds require, so the install needs
  AlmaLinux 10's **x86_64_v2** build specifically.
- **Current blocker:** my install attempt stalled at the Mac's boot media
  selector after choosing the USB installer. That's the next thing to
  troubleshoot — and exactly the kind of step worth writing down once it's
  solved.
- **Direction:** evaluating **Proxmox** as the hypervisor so I can run
  multiple Linux VMs for Ansible practice. I'm new to Proxmox, so that
  learning curve gets documented too.

## The plan

1. Get the AlmaLinux install booting and finished.
2. Decide bare-metal Linux vs. Proxmox, and write up why.
3. Stand up a small VM fleet and manage it with Ansible.
4. Later: a Wazuh SIEM VM with instrumented endpoints, detections mapped to
   MITRE ATT&CK. (After the A+ and Network+ exams.)

## What I'll write up next

- Solving the USB boot stall
- The hypervisor decision
- First Ansible playbooks against the lab VMs
