---
layout: page
title: projects
permalink: /projects/
description:
nav: true
nav_order: 2
horizontal: false
share_title: "Projects | Shai Bergman"
share_description: "Research projects by Shai Bergman and co-authors, with links to the papers, code, slides and talks."
---

<!-- _pages/projects.md -->
<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      <div class="col">
        <a href="{{ project.url | relative_url }}">
          <div class="card h-100 hoverable">
            <div class="card-figure">
              <img src="{{ project.card.image | relative_url }}" width="{{ project.card.width }}" height="{{ project.card.height }}" alt=""{% if forloop.index > 4 %} loading="lazy"{% endif %}>
            </div>
            <div class="card-body">
              <h2 class="card-title">{{ project.title }}</h2>
              <p class="card-text">{{ project.description }}</p>
            </div>
          </div>
        </a>
      </div>
    {% endfor %}
  </div>
</div>
