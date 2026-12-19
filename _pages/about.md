---
layout: about
title: about
permalink: /
subtitle: PhD Student · HCI · NLP · Social Computing

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I am **Shiwei Hong (Sewell Hong)**, a PhD student in Computer Science at [George Mason University](https://www.gmu.edu/), advised by [Prof. Zhicong Lu](https://cec.gmu.edu/profiles/zlu6).

My research examines how artificial intelligence interprets and participates in social life. Drawing on human–computer interaction (HCI), natural language processing (NLP), and social computing, I investigate the social and cultural contexts of human–AI interaction and language understanding.

I employ a range of empirical methods, including qualitative studies, controlled experiments, and computational analyses.

<nav class="home-quicklinks" aria-label="Explore my work">
  <a href="{{ '/research/' | relative_url }}">Research &rarr;</a>
  <a href="{{ '/publications/' | relative_url }}">Publications &rarr;</a>
</nav>

## News

<ul class="news-list" role="list">
  <li>
    <time datetime="2026-12">Dec 2026</time>
    <span>Our paper on <a href="{{ '/research/' | relative_url }}#companions">volumetric AI companions</a> was accepted to <strong>CHI 2027</strong>!</span>
  </li>
  <li>
    <time datetime="2026-11-06">Nov 2026</time>
    <span>Presented at the inaugural School of Computing PhD Research Symposium at GMU.</span>
  </li>
  <li>
    <time datetime="2026-10">Oct 2026</time>
    <span><a href="https://aclanthology.org/2026.emnlp-main.846/">You Really Didn’t Get That?</a> was selected for an <strong>oral presentation at EMNLP 2026</strong>!</span>
  </li>
  <li>
    <time datetime="2026-07">Jul 2026</time>
    <span><a href="https://aclanthology.org/2026.findings-acl.145/">Multi-Agent Comedy Club</a> appeared in <em>Findings of ACL 2026</em>.</span>
  </li>
  <li>
    <time datetime="2026-06-08">Jun 2026</time>
    <span>Our research on AI humor was featured in <a href="https://www.gmu.edu/news/2026-06/why-did-ai-agent-cross-road">George Mason University News</a>.</span>
  </li>
  <li>
    <time datetime="2026-05-28">May 2026</time>
    <span>Presented at <a href="https://cragl.cs.gmu.edu/capitalgraphics/2026/">Capital Graphics 2026</a>.</span>
  </li>
</ul>

## Publications

<div class="publications">

{% bibliography %}

</div>

<style>
  .home-quicklinks { display: flex; flex-wrap: wrap; gap: 0.5rem 1.5rem; margin: 1rem 0 1.4rem; font-weight: 500; }
  #news { clear: both; margin-bottom: 0.5rem; font-size: 1.45rem; }
  .news-list { list-style: none; margin: 0 0 1.7rem; padding: 0; font-size: 0.95rem; line-height: 1.5; }
  .news-list li { display: grid; grid-template-columns: 5.5rem minmax(0, 1fr); column-gap: 0.7rem; padding: 0.24rem 0; margin: 0; }
  .news-list time { white-space: nowrap; font-variant-numeric: tabular-nums; font-weight: 500; }
  .publications [id] { scroll-margin-top: 5rem; }
  @media (min-width: 576px) {
    .post .profile.float-right { width: min(27%, 12.5rem); margin-left: 1.6rem; }
  }
  @media (max-width: 575px) {
    .post .profile.float-right { width: 42%; max-width: 10rem; margin: 0 0 0 1rem; }
    .news-list li { grid-template-columns: 4.7rem minmax(0, 1fr); column-gap: 0.5rem; padding: 0.35rem 0; }
    .news-list time { font-size: 0.87rem; line-height: 1.65; }
  }
</style>
