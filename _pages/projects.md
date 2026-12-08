---
layout: default
title: Hayden Bergschneider - Portfolio
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% for project in site.projects %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" />
          {% if project.status %}
            <span class="project-status">{{ project.status }}</span>
          {% endif %}
          <p>{{ project.title}}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>