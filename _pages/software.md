---
layout: page
permalink: /software/
title: Software
description: R packages that implement the methods in my papers.
nav: true
nav_order: 4
---

{% include resources_style.liquid %}

<style>
  /* Software page: one package per block, in the layout of the Resources guides. */
  .pkg-head {
    display: flex;
    align-items: center;
    gap: 1.75rem;
    margin-bottom: 0.5rem;
  }
  .pkg-head .logo {
    flex: 0 0 auto;
    width: 132px;
    height: auto;
  }
  .pkg-head .name {
    font-family: SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace;
    font-size: 1.6rem;
    font-weight: bolder;
    margin: 0 0 0.25rem;
  }
  .pkg-head .tagline {
    margin: 0 0 0.6rem;
  }
  .pkg-head .meta {
    font-size: 0.8rem;
    color: var(--global-text-color-light);
    margin: 0 0 0.7rem;
  }
  .pkg-links a {
    display: inline-block;
    font-size: 0.85rem;
    padding: 0.2rem 0.75rem;
    margin: 0 0.4rem 0.3rem 0;
    border: 1px solid var(--global-theme-color);
    border-radius: 999px;
    color: var(--global-theme-color);
    text-decoration: none;
  }
  .pkg-links a:hover {
    background: var(--global-theme-color);
    color: var(--global-bg-color);
    text-decoration: none;
  }
  .pkg-fig {
    margin: 1.25rem 0 0.5rem;
  }
  .pkg-fig img {
    width: 100%;
    max-width: 680px;
    height: auto;
    background: #fff;
    border: 1px solid var(--global-divider-color);
    border-radius: 6px;
    padding: 0.5rem;
  }
  .pkg-fig figcaption {
    font-size: 0.8rem;
    color: var(--global-text-color-light);
    margin-top: 0.4rem;
  }
  @media (max-width: 576px) {
    .pkg-head {
      flex-direction: column;
      align-items: flex-start;
      gap: 0.75rem;
    }
    .pkg-head .logo {
      width: 104px;
    }
  }
</style>

<div id="markdown-content" markdown="1">

<div class="pkg-head">
  <img class="logo" src="{{ '/assets/img/cohortDD/logo.svg' | relative_url }}" alt="cohortDD logo">
  <div>
    <p class="name">cohortDD</p>
    <p class="tagline">Cohort Discontinuity Design: the effect of a dated event on each birth cohort, from repeated cross-sectional surveys.</p>
    <p class="meta">R package &middot; version 0.2.0 &middot; with Nicholas Mark and Lawrence L. Wu</p>
    <div class="pkg-links">
      <a href="https://wenhaojiangsoc.github.io/cohortDD/">Documentation</a>
      <a href="https://wenhaojiangsoc.github.io/cohortDD/articles/cohortDD.html">Get started</a>
      <a href="https://github.com/wenhaojiangsoc/cohortDD">Source on GitHub</a>
    </div>
  </div>
</div>

## What it does

An election, a ruling, or a killing caught on video reaches everyone alive at the same date, so no unexposed group exists at that date. The cohort discontinuity design holds age fixed instead. It compares respondents of a given age in a survey taken after the event with respondents who were the same age in the surveys just before it, and it uses the trend across those earlier cohorts to project what the exposed cohort would have reported without the event.

The gap between the observed mean and the projected one is the effect on that cohort. Repeating the comparison age by age gives the response of every cohort, which shows who responded and, with later surveys, for how long.

The package needs only repeated cross-sections with a survey year, the respondent's age, and a survey weight.

## Install

```r
# install.packages("remotes")
remotes::install_github("wenhaojiangsoc/cohortDD")
```

## A minimal example

The example is the killing of George Floyd in May 2020 and how safe the police make people feel, among non-Hispanic Whites in the Cooperative Election Study. Keskintürk (2026) studied this case with a difference-in-differences between young and older respondents. The call below estimates the response of each cohort aged 20 to 70 in 2020.

```r
library(cohortDD)
data(ces_police)

fit <- cdd(ces_police, outcome = "unsafe",
           onset = 2020,       # year of the event
           wave  = 2020,       # first survey after it
           H     = 1,          # surveys before the event (only 2016 has the item)
           b     = 2,          # pool ages within two years of each target age
           order = 0,          # 0 = mean of the earlier surveys, 1 = local-linear trend
           ages  = 20:70, continuous = TRUE,
           controls = c("factor(sex)", "factor(educ)"),
           reweight = "factor(sex)")

plot_profile(fit, honest = FALSE, ylab = "Effect on feeling unsafe (0-1 scale)")
```

<figure class="pkg-fig">
  <img src="{{ '/assets/img/cohortDD/profile.png' | relative_url }}" alt="Estimated effect of the killing of George Floyd on feeling unsafe with the police, by age in 2020.">
  <figcaption>Effect by age in 2020, with 95 percent confidence intervals. Cohorts under about 45 moved toward feeling unsafe and older cohorts did not.</figcaption>
</figure>

A young-versus-old difference-in-differences reports one number for this pattern. The profile shows where the response stops.

## Main functions

| Task | Functions |
| :--- | :--- |
| Estimate the effect by cohort | `cdd()`, `summary()` |
| Choose the trend and the number of earlier surveys | `cdd_bandwidth()`, `cdd_cv()` |
| Placebo dates and sensitivity | `cdd_placebo()`, `cdd_adjust()`, `cdd_breakdown()` |
| Age groups, cohorts followed over time, population average | `cdd_groups()`, `cdd_popavg()`, `cdd_design()` |
| Figures | `plot_design()`, `plot_profile()`, `plot_dynamics()`, `plot_bandwidth()` |

## Documentation

The [package website](https://wenhaojiangsoc.github.io/cohortDD/) has a full walk-through and one article per task.

| Article | Question it answers |
| :--- | :--- |
| [Get started](https://wenhaojiangsoc.github.io/cohortDD/articles/cohortDD.html) | How do I run the design from the raw surveys to a figure? |
| [The estimator and its inference](https://wenhaojiangsoc.github.io/cohortDD/articles/estimator.html) | What is computed, and how are the intervals built? |
| [Choosing the extrapolant and the window](https://wenhaojiangsoc.github.io/cohortDD/articles/bandwidth.html) | Mean or trend, and how many earlier surveys? |
| [Tests and falsification](https://wenhaojiangsoc.github.io/cohortDD/articles/tests.html) | Could the estimate arise without an event? |
| [Visualization](https://wenhaojiangsoc.github.io/cohortDD/articles/visualization.html) | Which figures does the package draw? |
| [Groups, trajectories and population averages](https://wenhaojiangsoc.github.io/cohortDD/articles/groups.html) | How do I summarize by age group or follow cohorts over time? |

## Reference

Jiang, Wenhao, Nicholas Mark, and Lawrence L. Wu. "Who Responds to an Unsettled Time, and for How Long? The Cohort Discontinuity Design and the Age Profile of Cultural Change." Working paper.

</div>
