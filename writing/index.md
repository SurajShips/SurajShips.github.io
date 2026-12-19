---
# WRITING PAGE — lists every note in the _posts folder, newest first.
layout: page
published: false   # change to true (or delete this line) to show it
title: "Writing"
eyebrow: "Writing"
heading: "Notes on building lending products"
lede: "Short pieces on how I approach lending journeys, integrations and product decisions."
description: "Notes by Suraj Singh on building digital lending products, embedded finance and API integrations."
---

<div class="cards cards-stacked" markdown="0">
{%- for post in site.posts %}
  <a class="card" href="{{ post.url | relative_url }}">
    <p class="card-meta">{{ post.date | date: "%-d %b %Y" }} · {{ post.read_time }}</p>
    <h3>{{ post.title }}</h3>
    <p>{{ post.summary }}</p>
    <span class="card-link">Read →</span>
  </a>
{%- endfor %}
</div>
