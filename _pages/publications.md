---
layout: page
permalink: /publications/
title: Publications
description: A list of selected publications.
years: [2026, 2025, 2023] # add a year here when you add a paper from a new year
nav: true
nav_order: 1
---
<!-- _pages/publications.md -->
<p class="equal-note">* Equal contribution</p>

<div class="publications">

{%- for y in page.years %}
  <h2 class="year">{{y}}</h2>
  {% bibliography -f papers -q @*[year={{y}}]* %}
{% endfor %}

</div>
