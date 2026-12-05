---
layout: page
permalink: /lab/
title: Lab
description: The Work, Place, and Time Lab studies how inequality is organized through work, physical space, and time.
nav: true
nav_order: 8
---

<style>
  /* Lab page: same entry pattern as the Software page (rule-separated entries, outline pill links). */
  .lab h2 {
    font-size: 1.5rem;
    margin: 1.5rem 0 0.75rem;
  }
  .lab .entry {
    padding: 0.5rem 0 1.5rem;
  }
  .lab .entry p {
    margin: 0 0 0.6rem;
  }
  .lab .meta {
    font-size: 0.8rem;
    color: var(--global-text-color-light);
    margin: 0 0 0.8rem;
  }
  .lab iframe {
    display: block;
    width: 100%;
    height: 620px;
    border: 0;
    margin: 0 0 0.6rem;
  }
  .lab .links a {
    display: inline-block;
    font-size: 0.85rem;
    padding: 0.2rem 0.75rem;
    margin: 0 0.4rem 0.3rem 0;
    border: 1px solid var(--global-theme-color);
    border-radius: 999px;
    color: var(--global-theme-color);
    text-decoration: none;
  }
  .lab .links a:hover {
    background: var(--global-theme-color);
    color: var(--global-bg-color);
  }
</style>

<div class="lab">

<h2>Projects</h2>

<div class="entry">
  <div class="title"><b>Disaster Thresholds and Unequal Recovery</b></div>
  <p class="meta">With Duke undergraduate research assistants &middot; data collection in progress</p>
  <p>After a disaster, FEMA recommends federal Public Assistance when a county's assessed damage per resident crosses a fixed threshold. We use that threshold to ask whether a race-neutral rule shapes local housing wealth, and for whom. The lab is assembling the first county-level file of federal damage assessments, including counties assessed but left out of requests, linked to housing and mortgage records.</p>
  <iframe id="atlas" src="{{ '/assets/lab/disaster-atlas/' | relative_url }}" title="Disaster threshold atlas" loading="lazy"></iframe>
  <div class="links">
    <a href="{{ '/assets/lab/disaster-atlas/' | relative_url }}">Open the atlas</a>
  </div>
</div>

<h2>Join</h2>

<p>Duke undergraduates can join as research assistants on public-records requests, data digitizing, record linkage, and mapping. No prior experience is required. Email <a href="mailto:wenhao.jiang@duke.edu">wenhao.jiang@duke.edu</a> with a CV and a few lines on what interests you.</p>

</div>

<script>
  const atlasTheme = () => {
    const f = document.getElementById("atlas");
    if (f && f.contentWindow) f.contentWindow.postMessage({ theme: document.documentElement.getAttribute("data-theme") }, "*");
  };
  document.getElementById("atlas").addEventListener("load", atlasTheme);
  new MutationObserver(atlasTheme).observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme"] });
  window.addEventListener("message", (e) => {
    const f = document.getElementById("atlas");
    if (f && e.source === f.contentWindow && e.data && e.data.atlasHeight) f.style.height = e.data.atlasHeight + 8 + "px";
  });
</script>
