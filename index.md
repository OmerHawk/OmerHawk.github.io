---
layout: default
title: Home
---

# Welcome!

I am Ömer Şahin, a third-year Computer Engineering student at Necmettin Erbakan University. Welcome to my personal website!

---

## About Me

I focus on embedded systems, software development, and hardware design. I enjoy working with microcontrollers (STM32, PIC16F), C/C++ programming, desktop application development with Qt, and custom hardware integration.

---

## Presentation Topic

Real-Time Telemetry & IoT Architecture in Formula 1
* 📄 [Presentation Slides (PDF)](./f1.pdf)

---
### How Does GPS Work on Your Phone?

Every time you open a map app, your phone talks to satellites thousands of kilometers away. This presentation explains how satellites, atomic clocks and trilateration help your phone find your location, and how A-GPS makes it faster.

[Read my blog post about this topic →]({{ '/blog/' | relative_url }})

---

## Latest Blog Posts

{% for post in site.posts limit:3 %}
- [{{ post.title }}]({{ post.url | relative_url }}) ({{ post.date | date: "%d %B %Y" }})
{% endfor %}

[All posts →]({{ '/blog/' | relative_url }})
