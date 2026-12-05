---
layout: page
permalink: /lab/
title: Lab
description: The Work, Place, and Time Lab studies how inequality is organized through work, physical space, and time.
nav: false
nav_order: 8
---

<style>
  /* Lab page: one card per project, same pattern as the Software page. Projects live in _data/lab.yml. */
  .proj {
    display: flex;
    align-items: center;
    gap: 1.75rem;
    padding: 1.5rem 0;
    border-top: 1px solid var(--global-divider-color);
  }
  .proj:first-of-type {
    border-top: none;
    padding-top: 0.5rem;
  }
  .proj .thumb {
    flex: 0 0 auto;
    width: 220px;
    height: auto;
  }
  .proj .title {
    font-weight: bold;
    margin: 0 0 0.3rem;
  }
  .proj .tagline {
    margin: 0 0 0.5rem;
    text-align: left;
  }
  .proj .meta {
    font-size: 0.8rem;
    color: var(--global-text-color-light);
    margin: 0 0 0.7rem;
    text-align: left;
  }
  .proj .links a {
    display: inline-block;
    font-size: 0.85rem;
    padding: 0.2rem 0.75rem;
    margin: 0 0.4rem 0.3rem 0;
    border: 1px solid var(--global-theme-color);
    border-radius: 999px;
    color: var(--global-theme-color);
    text-decoration: none;
  }
  .proj .links a:hover {
    background: var(--global-theme-color);
    color: var(--global-bg-color);
    text-decoration: none;
  }
  .lab-join {
    margin-top: 1.5rem;
    padding-top: 1.5rem;
    border-top: 1px solid var(--global-divider-color);
  }
  @media (max-width: 576px) {
    .proj {
      flex-direction: column;
      align-items: flex-start;
      gap: 0.75rem;
    }
    .proj .thumb {
      width: 100%;
    }
  }
</style>

{% for p in site.data.lab.projects %}

<div class="proj">
  <a href="{{ p.page | relative_url }}"><img class="thumb" src="{{ p.image | relative_url }}" alt="{{ p.title }}"></a>
  <div>
    <p class="title"><a href="{{ p.page | relative_url }}">{{ p.title }}</a></p>
    <p class="tagline">{{ p.tagline }}</p>
    <p class="meta">{{ p.meta }}</p>
    <div class="links">
      <a href="{{ p.page | relative_url }}">Project</a>
      {% for l in p.links %}<a href="{{ l.url | relative_url }}">{{ l.label }}</a>{% endfor %}
    </div>
  </div>
</div>
{% endfor %}

<div class="lab-join">
  <p>Duke undergraduates can join as research assistants. No prior experience is required. Email <a href="mailto:wenhao.jiang@duke.edu">wenhao.jiang@duke.edu</a> with a CV and a few lines on what interests you.</p>
</div>
