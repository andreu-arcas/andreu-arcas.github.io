---
title: "STOR-i"
layout: page
permalink: /stor-i/
---

# STOR-i

I joined STOR-i in October 2026. STOR-i is a world-class Centre for Doctoral Training (CDT) that offers a fully-funded MRes + PhD training programme in Statistics and Operational Research. It is a cohort-based CDT that aims to develop research leaders by solving real-world problems from industry, academic and charitable partners. I am very glad to be part of STOR-i!

<div class="chip-container" markdown="0">
<a href="{{ 'https://www.lancaster.ac.uk/stor-i/' }}" class="chip">STOR-i website</a>
</div>

<iframe style="width: 100%; aspect-ratio: 16/9; border: 0;"
        src="https://www.youtube.com/embed/7ZL7N8WrN-0" allowfullscreen></iframe>

{% if site.data.funders %}
<div class="section-card">
<!-- <h4>Sponsors</h4> -->
<div class="sponsor-logos" style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: var(--space-6);">
{% for funder in site.data.funders %}
<a href="{{ funder.url }}" target="_blank"><img src="{{ funder.image | prepend: '/images/' | relative_url }}" alt="Funder logo" style="max-height: 80px; max-width: 200px; border-radius: 0;" loading="lazy"></a>
{% endfor %}
</div>
</div>
{% endif %}
