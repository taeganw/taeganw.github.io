---
title: Resume
permalink: /resume/
eyebrow: Experience and credentials
description: Experience, education, certifications, and technical capabilities for Taegan Williams.
---
<section class="resume-block">
  <h2>Profile</h2>
  <div class="card prose-flow">
    {% for item in site.data.resume.summary %}
    <p>{{ item }}</p>
    {% endfor %}
  </div>
</section>

<section class="resume-block">
  <h2>Experience</h2>
  <div class="timeline">
    {% for item in site.data.resume.experience %}
    <article class="timeline-item">
      <div class="timeline-item__meta">
        <div>
          <h3>{{ item.role }}</h3>
          <p>{{ item.organization }} · {{ item.location }}</p>
        </div>
        <p class="muted">{{ item.period }}</p>
      </div>
      <ul>
        {% for highlight in item.highlights %}
        <li>{{ highlight }}</li>
        {% endfor %}
      </ul>
    </article>
    {% endfor %}
  </div>
</section>

<section class="resume-block">
  <h2>Education</h2>
  <div class="timeline">
    {% for item in site.data.resume.education %}
    <article class="timeline-item">
      <div class="timeline-item__meta">
        <div>
          <h3>{{ item.school }}</h3>
          <p>{{ item.credential }} · {{ item.location }}</p>
        </div>
        <p class="muted">{{ item.period }}</p>
      </div>
      <ul>
        {% for detail in item.details %}
        <li>{{ detail }}</li>
        {% endfor %}
      </ul>
    </article>
    {% endfor %}
  </div>
</section>

<section class="resume-block">
  <h2>Certifications</h2>
  <div class="card">
    <ul class="tag-list" aria-label="Certifications">
      {% for certification in site.data.resume.certifications %}
      <li>{{ certification }}</li>
      {% endfor %}
    </ul>
  </div>
</section>

<section class="resume-block">
  <h2>Capabilities and tools</h2>
  <div class="grid grid--two">
    {% for capability in site.data.resume.capabilities %}
    <div class="card">
      <h3>{{ capability.title }}</h3>
      <ul class="list-clean">
        {% for item in capability.items %}
        <li>{{ item }}</li>
        {% endfor %}
      </ul>
    </div>
    {% endfor %}
  </div>
</section>

<div class="button-row">
  <a class="button" href="{{ '/Resume.pdf' | relative_url }}">Download full resume</a>
</div>
