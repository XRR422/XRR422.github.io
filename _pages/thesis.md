---
layout: archive
title: "Theses"
permalink: /thesis/
author_profile: false
---

<p>This page collects my doctoral and master's research. Entries use the same citation-oriented format as the Papers page.</p>

{% include base_path %}

{% for post in site.publications reversed %}
  {% if post.permalink == "/publication/phd-thesis" or post.permalink == "/publication/load-balancing-for-parallel-loop-scheduling" %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

## Thesis files

PDF files deposited in this repository are available below.

{% for static_file in site.static_files %}
  {% if static_file.path contains "/files/theses/" and static_file.extname == ".pdf" %}
- [{{ static_file.basename | replace: "-", " " | replace: "_", " " }}]({{ static_file.path | relative_url }})
  {% endif %}
{% endfor %}
