---
layout: page
permalink: /software/
title: Software
description: R and Python packages that implement the methods in my papers.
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
    width: 108px;
    height: auto;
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
      width: 88px;
    }
  }
</style>

<div class="pkg">
  <img class="logo" src="{{ '/assets/img/cohortDD/logo.svg' | relative_url }}" alt="cohortDD logo">
  <div>
    <p class="tagline">cohortDD implements the Cohort Discontinuity Design, which estimates the effect of a dated event on each birth cohort from repeated cross-sectional surveys.</p>
    <p class="meta">R package &middot; version 0.2.4 &middot; with Nicholas Mark and Lawrence L. Wu</p>
    <div class="links">
      <a href="{% post_url 2026-11-30-cohortdd %}">Overview</a>
      <a href="https://wenhaojiangsoc.github.io/cohortDD/">Documentation</a>
      <a href="https://wenhaojiangsoc.github.io/cohortDD/articles/cohortDD.html">Get started</a>
      <a href="https://github.com/wenhaojiangsoc/cohortDD">Source on GitHub</a>
    </div>
  </div>
</div>

<div class="pkg">
  <img class="logo" src="{{ '/assets/img/interactionVLM/logo.svg' | relative_url }}" alt="interactionVLM logo">
  <div>
    <p class="tagline">interactionVLM implements an image-driven measure of social interaction, which judges whether nearby pairs of people in a photograph interact and links them into groups.</p>
    <p class="meta">Python package &middot; version 1.0.0 &middot; with <a href="https://bruceyy.com/">Yue Yu</a> and Siwei Cheng</p>
    <div class="links">
      <a href="{% post_url 2026-12-21-interactionvlm %}">Overview</a>
      <a href="https://huggingface.co/wenhaojiangsoc/interactionVLM">Model weights</a>
      <a href="https://github.com/wenhaojiangsoc/interactionVLM#get-started">Get started</a>
      <a href="https://github.com/wenhaojiangsoc/interactionVLM">Source on GitHub</a>
    </div>
  </div>
</div>
