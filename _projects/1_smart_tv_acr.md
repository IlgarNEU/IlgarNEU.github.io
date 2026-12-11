---
layout: page
title: Smart TV content tracking
description: How U.S. smart TVs use Automatic Content Recognition (ACR) to report what you watch
importance: 1
category: PhD research
---

Smart TVs from major manufacturers use **Automatic Content Recognition (ACR)** to identify what is on screen and send that information to remote servers. This project measures that tracking from the network.

**What we did**

- Identified the network endpoints that U.S. smart TVs use for ACR, which manufacturers do not disclose publicly.
- Wrote Python scripts that control smart TVs automatically and ran 5,943 automated experiments to observe when and how ACR traffic is sent.
- Used network measurements to infer the privacy risks that ACR creates for users.

**Security disclosure.** During this work we found unencrypted traffic to an unauthenticated MQTT server that exposed more than 57 million records from about one million smart TVs worldwide. We reported the issue to the manufacturer, which then encrypted the traffic.

**Publication.** First-author paper accepted to PoPETs 2027.

{% bibliography --query @*[key=mammadov2027watching]* %}
