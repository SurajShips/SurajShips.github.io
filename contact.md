---
# CONTACT PAGE. The booking calendar appears automatically once
# booking_url is set in _config.yml.
layout: page
title: "Contact"
eyebrow: "Contact"
heading: "Let's talk about what you're building."
lede: "Pick a 30-minute slot below. Tell me a little about your product or challenge, and I'll come prepared."
description: "Book a 30-minute intro call with Suraj Singh, or reach out by email or LinkedIn."
---

{% if site.booking_url contains "calendly.com" %}
<div class="calendly-inline-widget" data-url="{{ site.booking_url }}?hide_gdpr_banner=1" style="min-width:280px;height:700px;"></div>
<script src="https://assets.calendly.com/assets/external/widget.js" async></script>
{% else %}
<div class="actions" markdown="0">
{% include book-button.html %}
</div>
{% endif %}

<ul class="contact-list">
  <li><span class="contact-label">Email</span><a href="mailto:{{ site.email }}">{{ site.email }}</a></li>
  <li><span class="contact-label">LinkedIn</span><a href="{{ site.linkedin }}" target="_blank" rel="noopener">linkedin.com/in/surajsingh17</a></li>
  <li><span class="contact-label">Based in</span><span>{{ site.location }}</span></li>
  <li><span class="contact-label">Resume</span><a href="{{ site.resume | relative_url }}">Download (PDF)</a></li>
</ul>
