---
layout: page
permalink: /lab/disaster-thresholds/
title: Disaster Thresholds and Unequal Recovery
description: A project of the Work, Place, and Time Lab.
---

<style>
  .lab-project h2 {
    font-size: 1.5rem;
    margin: 2rem 0 0.75rem;
  }
  .lab-project iframe {
    display: block;
    width: 100%;
    height: 620px;
    border: 0;
    margin: 0.5rem 0;
  }
</style>

<div class="lab-project">

<h2>The question</h2>

<p>After a disaster, FEMA recommends federal Public Assistance when a county's assessed damage per resident crosses a fixed threshold. The rule makes no reference to race. We ask whether crossing it changes local housing markets, and whether the consequences differ by the racial composition of the places it sorts.</p>

<h2>The design</h2>

<p>Counties just above and just below the threshold are hit by the same storms in the same states and years. Comparing them, a regression discontinuity design, isolates what federal designation does to the places that receive it.</p>

<h2>The data</h2>

<p>Published FEMA reports list only the counties that governors included in a request; counties that FEMA assessed but left out are missing. The lab is assembling the first county-level file of federal damage assessments that includes them, from federal and state records requests and digitized reports, linked to Census demographics, home values, and mortgage records. The dataset will be released with documentation.</p>

<h2>The atlas</h2>

<p>Every county in a Public Assistance request since 2007, by where its damage fell relative to the threshold and by its Black population share. Hover over a county for its numbers.</p>

<iframe id="atlas" src="{{ '/assets/lab/disaster-atlas/' | relative_url }}" title="Disaster threshold atlas" loading="lazy"></iframe>

<h2>The team</h2>

<p>Wenhao Jiang with Duke undergraduate research assistants working on records requests, digitizing, record linkage, and mapping. To join, see the <a href="{{ '/lab/' | relative_url }}">Lab page</a>.</p>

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
