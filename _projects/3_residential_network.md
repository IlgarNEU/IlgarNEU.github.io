---
layout: page
title: Residential network measurement
description: A 24/7 view of Internet traffic from Columbia University's residential network
importance: 1
category: MS research
---

At Columbia University, I worked in Prof. Ethan Katz-Bassett's lab on measuring Internet traffic from the university's residential buildings.

**Building the pipeline.** The lab's collection pipeline originally captured only four hours of traffic per day. I programmed a PISA switch in P4 to turn it into a continuous 24/7 system, which became a shared resource for the lab. I also automated DNS traffic collection on a programmable router.

**DNS findings.** Using this data, I found inefficiencies in how popular applications use DNS, including configurations that slow service recovery during site outages.

**Netflix live events.** I inferred viewer quality of experience from encrypted packet traces during Netflix's two most-viewed live events, Jake Paul vs. Mike Tyson (November 2024) and NFL Christmas Gameday (December 2024). After confirming with active measurements that Netflix uses 2-second chunks for live streaming, I isolated live flows by chunk-request timing and inferred each flow's video bitrate and stalls.

- 91% of video chunks exceeded 5 Mbps during the NFL games, compared with 3% during the fight.
- 15.2% of flows during the fight showed likely freezes, compared with 2.6% during the NFL games.

The results suggest Netflix improved its live delivery between the two events.

{% bibliography --query @*[key=yu2025internet]* %}
{% bibliography --query @*[key=yu2025residential]* %}
