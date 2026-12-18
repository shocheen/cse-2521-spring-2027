---
layout: home
title: Building AI with AI
nav_order: 1
permalink: /
seo:
  type: Course
  name: Building AI with AI
---

# {{ page.title }}
{: .mb-2 }

{{ site.title }} &middot; {{ site.semester }} &middot; {{ site.university }}
{: .fs-4 .text-grey-dk-100 .mt-0 }

<section class="announcement" aria-labelledby="announcements">
  <h2 id="announcements">Announcements</h2>
  <p>Our first class will meet on <strong><time datetime="2027-01-12">Tuesday, January 12, 2027</time></strong> at {{ site.data.course.time }}</p>
</section>

## Instructors

{% for instructor in site.data.course.instructors %}[{{ instructor.name }}]({{ instructor.url }}){% unless forloop.last %} and {% endunless %}{% endfor %}

## Class meetings

{% include meetings.md %}

[Logistics]({{ '/logistics/' | relative_url }}){: .btn .mr-2 .mb-2 }
[Schedule and lectures]({{ '/schedule/' | relative_url }}){: .btn .btn-primary .mb-2 }
