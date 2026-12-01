---
layout: page
permalink: /software/
title: Software
description: R packages that implement the methods in my papers.
nav: true
nav_order: 4
---

<style>
  /* Software page: one card per package. Details live in a Resources post. */
  .pkg {
    display: flex;
    align-items: center;
    gap: 1.75rem;
    padding: 1.5rem 0;
    border-top: 1px solid var(--global-divider-color);
  }
  .pkg:first-of-type {
    border-top: none;
    padding-top: 0.5rem;
  }
  .pkg .logo {
    flex: 0 0 auto;
    width: 120px;
    height: auto;
  }
  .pkg .name {
    font-size: 1.15rem;
    font-weight: bolder;
    margin: 0 0 0.25rem;
    text-align: left;
  }
  .pkg .tagline {
    margin: 0 0 0.5rem;
    text-align: left;
  }
  .pkg .meta {
    font-size: 0.8rem;
    color: var(--global-text-color-light);
    margin: 0 0 0.7rem;
    text-align: left;
  }
  .pkg .links a {
    display: inline-block;
    font-size: 0.85rem;
    padding: 0.2rem 0.75rem;
    margin: 0 0.4rem 0.3rem 0;
    border: 1px solid var(--global-theme-color);
    border-radius: 999px;
    color: var(--global-theme-color);
    text-decoration: none;
  }
  .pkg .links a:hover {
    background: var(--global-theme-color);
    color: var(--global-bg-color);
    text-decoration: none;
  }
  @media (max-width: 576px) {
    .pkg {
      flex-direction: column;
      align-items: flex-start;
      gap: 0.75rem;
    }
    .pkg .logo {
      width: 96px;
    }
  }
</style>

<div class="pkg">
  <img class="logo" src="{{ '/assets/img/cohortDD/logo.svg' | relative_url }}" alt="cohortDD logo">
  <div>
    <p class="name">cohortDD</p>
    <p class="tagline">Cohort Discontinuity Design: the effect of a dated event on each birth cohort, from repeated cross-sectional surveys.</p>
    <p class="meta">R package &middot; version 0.2.0 &middot; with Nicholas Mark and Lawrence L. Wu</p>
    <div class="links">
      <a href="{% post_url 2026-11-30-cohortdd %}">Overview</a>
      <a href="https://wenhaojiangsoc.github.io/cohortDD/">Documentation</a>
      <a href="https://wenhaojiangsoc.github.io/cohortDD/articles/cohortDD.html">Get started</a>
      <a href="https://github.com/wenhaojiangsoc/cohortDD">Source on GitHub</a>
    </div>
  </div>
</div>
