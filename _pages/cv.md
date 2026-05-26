---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* [Degree], [Department], [University], [Year] - present
* [Degree], [Department], [University], [Year]

Research experience
======
* [Year] - present: [Role], [Lab / University]
  * Advisor: [Advisor Name]
  * Topic: [Research direction]
  
Skills
======
* [Research skill / method]
* [Programming language / framework]
* [System / ML / graphics / theory keyword]

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Awards and service
======
* [Award / scholarship / service], [Year]
