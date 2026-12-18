---
layout: page
title: Logistics
permalink: /logistics/
nav_order: 2
---

# Logistics

## Class meetings

{% include meetings.md %}

See the [schedule and lectures]({{ '/schedule/' | relative_url }}) page for meeting dates and spring break.

## Instructor contact information

{% for instructor in site.data.course.instructors %}
[**{{ instructor.name }}**]({{ instructor.url }})<br>
[{{ instructor.email }}](mailto:{{ instructor.email }})
{% endfor %}
