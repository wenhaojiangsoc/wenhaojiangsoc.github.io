---
layout: post
title: "interactionVLM: measuring social interaction in photographs in Python"
description: Estimate who is interacting with whom in a photograph and link interacting pairs into groups.
date: 2026-12-21
categories: software
related_posts: false
toc:
  sidebar: left
---

<style>
  .pkg-figs {
    display: flex;
    gap: 1.25rem;
    align-items: flex-start;
    margin: 1.25rem 0 0.5rem;
  }
  .pkg-figs .pkg-fig {
    flex: 1 1 0;
    margin: 0;
  }
  @media (max-width: 720px) {
    .pkg-figs {
      flex-direction: column;
    }
  }
  .pkg-fig {
    margin: 1.25rem 0 0.5rem;
  }
  .pkg-fig img {
    width: 100%;
    max-width: 100%;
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
</style>

`interactionVLM` is a Python package, written with [Yue Yu](https://bruceyy.com/) and Siwei Cheng, that implements an image-driven measure of micro-level social interaction. This page explains what the method does and shows a minimal example. The source and full instructions are on [GitHub](https://github.com/wenhaojiangsoc/interactionVLM), and the model weights are on [Hugging Face](https://huggingface.co/wenhaojiangsoc/interactionVLM).

## What it does

Six people standing close together at a conference reception could be holding one conversation, two smaller ones, or none at all. Proximity cannot tell these apart, and coding by hand who is talking with whom does not scale beyond a few hundred photographs. The package detects the people in a photograph and, for each nearby pair, shows a fine-tuned vision-language model two views: one that isolates the pair, so that posture and orientation are easy to see, and one that keeps the surrounding scene, so that a third person who completes a circle is not missed.

The model judges whether the two people are interacting and, if they are, assigns one of four forms: a group circle, a face-to-face dyad, a side-by-side pair, or shared gaze. People connected by predicted interactions form a group, so the pair judgments add up to the groups in each photograph.

The package needs only the photographs. It downloads the model on first use and runs locally, so the images do not leave the machine.

## Install

```bash
# Python 3.11 and a GPU with BF16 support; install PyTorch for your hardware first
git clone https://github.com/wenhaojiangsoc/interactionVLM.git
cd interactionVLM
python -m pip install -r requirements.txt
```

## A minimal example

The example is an illustration of six people at a conference reception, bundled with the package. The call below detects the people, scores every nearby pair, and saves an annotated copy of the image.

```bash
python predict.py assets/example_input.png --draw
```

<div class="pkg-figs">
  <figure class="pkg-fig">
    <img src="{{ '/assets/img/interactionVLM/example_input.png' | relative_url }}" alt="Illustration of six people talking at a conference reception.">
    <figcaption>Panel A: the input, an illustration bundled with the package.</figcaption>
  </figure>
  <figure class="pkg-fig">
    <img src="{{ '/assets/img/interactionVLM/example_output.png' | relative_url }}" alt="The same scene with each person numbered and boxed, people 1 to 3 in red and people 4 to 6 in blue.">
    <figcaption>Panel B: the output. Each person is numbered from left to right, and people in the same group share a box color.</figcaption>
  </figure>
</div>

Of the 15 pairs, the model judges five to be interacting, which links the six people into two groups, people 1 to 3 and people 4 to 6. The results are written to three tables in `interactionvlm_out/`: `pairs.csv` has one row per scored pair, `persons.csv` one row per person with their group, and `photos.csv` one row per image with counts of people, interacting pairs, and groups. To analyze your own photographs, pass a file or a folder in place of the example.

## Main options

| Task | Option |
| :--- | :--- |
| Analyze a folder of photographs | `python predict.py photos/` |
| Choose the output folder | `--out results` |
| Save annotated images | `--draw` |
| Supply your own person boxes instead of the detector | `--boxes boxes.json` |
| Change which photographs and pairs are scored | `--max_people`, `--max_dist` |
| Run on a smaller GPU | `--load_in_4bit` |

## How well it works

We fine-tuned Molmo3-4B on 20,000 pairs from conference photographs and used another 500 conference pairs to decide when to stop training. We then compared the model with human coders on held-out conference photographs and on photographs of everyday settings in New York City, none of which entered training.

| Evaluation sample | Pairs | Pair F1 | Group F1 |
| :--- | ---: | ---: | ---: |
| Held-out conference photographs | 4,920 | 0.837 | 0.836 |
| New York City photographs, up to 12 people | 7,346 | 0.730 | 0.727 |

These scores use the study's own pairs and crops. Detection and pair selection on new photographs can change them, and a single frame can make strangers look like companions or hide an exchange, so hand-code a sample from each new setting before drawing conclusions.

## Documentation

| Resource | Question it answers |
| :--- | :--- |
| [README](https://github.com/wenhaojiangsoc/interactionVLM#get-started) | How do I install the package, run it, and read its output? |
| [Model card](https://huggingface.co/wenhaojiangsoc/interactionVLM) | How was the model trained and evaluated, and what are its limits? |

## Reference

Yu, Yue, Wenhao Jiang, and Siwei Cheng. "Measuring Micro-Level Social Interactions: An Image-Driven Computational Approach." Working paper.
