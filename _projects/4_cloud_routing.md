---
layout: page
title: Cloud ingress routing
description: Optimizing how cloud and content providers route user traffic
importance: 2
category: MS research
---

Large cloud and content providers must route user traffic across a constantly changing public Internet. To handle traffic surges and failures, they often over-provision capacity or fall back on emergency systems.

This project explores a proactive alternative: optimizing BGP configurations ahead of time so that providers can meet their routing goals, such as latency, cost, and capacity, at the same time. I ran measurements on the **RIPE Atlas** platform to evaluate the approach under real Internet conditions.

This work will appear at **USENIX NSDI 2027**. More details will follow once the paper is published.

{% bibliography --query @*[key=koch2027sculptor]* %}