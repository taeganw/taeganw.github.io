---
title: Projects
permalink: /projects/
eyebrow: Selected work
description: Projects spanning security research, cyber ranges, software development, and applied technical delivery.
---
{% assign ordered_projects = site.projects | sort: "order" %}
<p>
  This portfolio is intentionally balanced. The strongest emphasis is on cybersecurity and research work, but I also keep selected software and delivery projects here because they show the broader engineering context behind that work.
</p>

<div class="grid grid--two">
  {% for project in ordered_projects %}
  <div>{% include project-card.html project=project %}</div>
  {% endfor %}
</div>
