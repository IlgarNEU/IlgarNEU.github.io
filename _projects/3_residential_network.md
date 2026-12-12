---
layout: page
title: Residential network measurement
description: A 24/7 view of Internet traffic from Columbia University's residential network
importance: 1
category: MS research
---

At Columbia University, I worked in Prof. Ethan Katz-Bassett's lab on measuring Internet traffic from the university's residential buildings.

**Building the pipeline.** The lab's collection pipeline originally captured only four hours of traffic per day. I programmed a PISA switch in P4 to turn it into a continuous 24/7 system, which became a shared resource for the lab. I also automated DNS traffic collection on a programmable router.

**DNS findings.** Using this data, I found inefficiencies in how popular applications use DNS, including configurations that slow service recovery during site outages. These findings contributed to our ACM CoNEXT 2025 paper, which received the **Best Paper Award**.

{% bibliography --query @*[key=zhu2025pareto]* %}
{% bibliography --query @*[key=yu2025internet]* %}
{% bibliography --query @*[key=yu2025residential]* %}