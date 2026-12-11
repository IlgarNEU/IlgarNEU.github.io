---
layout: page
title: Cloud ingress routing
description: Evaluating BGP configurations for cloud and content providers
importance: 2
category: MS research
---

Large cloud and content providers must route user traffic across a constantly changing public Internet. To handle surges and failures, they often over-provision capacity or fall back on emergency systems.

I ran measurements on the **RIPE Atlas** platform to evaluate a system that proactively optimizes BGP configurations for cloud ingress routing, balancing latency, cost, and capacity at the same time.

Related work from Prof. Ethan Katz-Bassett's lab on cloud routing appeared at ACM CoNEXT 2025, where our paper received the **Best Paper Award**.

{% bibliography --query @*[key=zhu2025pareto]* %}
