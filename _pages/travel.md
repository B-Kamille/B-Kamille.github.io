---
title: "旅行"
layout: archive
permalink: /travel/
author_profile: false
classes: wide
---

## 愿望单

<div class="grid__wrapper">
{% assign trips = site.travel | where: "status", "wishlist" %}
{% for post in trips %}
  {% include archive-single.html type="grid" %}
{% endfor %}
</div>

## 旅行档案
<div class="grid__wrapper">
{% assign trips = site.travel | where: "status", "completed" | sort: "date" | reverse %}
{% for post in trips %}
  {% include archive-single.html type="grid" %}
{% endfor %}
</div>