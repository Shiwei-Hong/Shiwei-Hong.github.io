---
layout: page
title: research
permalink: /research/
description: How does AI interpret and participate in social life?
nav: true
nav_order: 2
---

<section class="research-area" aria-labelledby="interaction">
  <h2 id="interaction">Human–AI interaction in everyday life</h2>
  <div class="paper-list">
  <article class="paper-card" id="companions">
    <div class="paper-card__body">
      <p class="paper-card__venue">CHI 2027 · Accepted</p>
      <h3>What roles do people imagine for AI companions at home?</h3>
    </div>
    <div class="paper-card__body">
      <p>We analyzed suggestions from two Discord communities for AI companions that appear as 3D characters. Members imagined companions that could quietly share a room and remember their time together. They also wanted to decide what a companion could reveal about their relationship when others were present.</p>
      <div class="paper-card__links">
        <a href="{{ '/publications/' | relative_url }}#hong-etal-2027-companions">Living with Domestic Volumetric AI Companions &rarr;</a>
        <a href="https://arxiv.org/abs/2612.39895">arXiv</a>
      </div>
    </div>
  </article>
  </div>
</section>

<section class="research-area" aria-labelledby="language">
  <h2 id="language">Language and social context</h2>
  <div class="paper-list">
  <article class="paper-card" id="pragmatics">
    <a class="paper-card__visual" href="https://aclanthology.org/2026.emnlp-main.846/" target="_blank" rel="noopener noreferrer" aria-label="Read You Really Didn't Get That?">
      <img src="{{ '/assets/img/research-social-pragmatics.png' | relative_url }}" alt="Figure 1 from You Really Didn't Get That?: three real Chinese online comments with their contextual pragmatic interpretation questions" loading="lazy" />
    </a>
    <div class="paper-card__body">
      <p class="paper-card__venue">EMNLP 2026 · Oral</p>
      <h3>Can a model tell what a comment means in context?</h3>
      <p>A model can recognize that a reply is playful and still misunderstand the speaker’s intent. We tested this by pairing Chinese social media comments with the conversations that led up to them. Across 4,735 questions, eight language models averaged 68.7% accuracy. Human readers scored 90.8%.</p>
      <div class="paper-card__links">
        <a href="https://aclanthology.org/2026.emnlp-main.846/">You Really Didn’t Get That? ↗</a>
        <a href="https://arxiv.org/abs/2609.04384">arXiv ↗</a>
      </div>
    </div>
  </article>

  <article class="paper-card" id="comedy">
    <a class="paper-card__visual" href="https://aclanthology.org/2026.findings-acl.145/" target="_blank" rel="noopener noreferrer" aria-label="Read Multi-Agent Comedy Club">
      <img src="{{ '/assets/img/research-comedy-club.png' | relative_url }}" alt="Figure 1 from Multi-Agent Comedy Club: host, performers, critics, audience, vector database memory and human annotation" loading="lazy" />
    </a>
    <div class="paper-card__body">
      <p class="paper-card__venue">Findings of ACL 2026</p>
      <h3>Can audience feedback help AI write better comedy?</h3>
      <p>We let AI performers draw on earlier discussions among simulated critics and audience members when writing new stand-up routines. In 250 paired comparisons, expert judges preferred the version written with feedback 75.6% of the time. Some routines also became more aggressive.</p>
      <div class="paper-card__links">
        <a href="https://aclanthology.org/2026.findings-acl.145/">Multi-Agent Comedy Club ↗</a>
        <a href="https://www.gmu.edu/news/2026-06/why-did-ai-agent-cross-road">GMU interview ↗</a>
      </div>
    </div>
  </article>
  </div>
</section>

<style>
  .research-area { margin: 0 0 2.2rem; }
  .research-area > h2 { margin: 0 0 1rem; font-size: 1.45rem; line-height: 1.35; }
  .paper-list { display: grid; gap: 1.3rem; }
  .paper-card {
    display: grid;
    grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.35fr);
    scroll-margin-top: 5rem;
    overflow: hidden;
    border: 1px solid var(--global-divider-color, #d9d9d9);
    border-radius: 0.8rem;
    background: var(--global-card-bg-color, transparent);
  }
  .paper-card__visual { display: flex; align-items: center; background: #fff; }
  .paper-card__visual img { width: 100%; height: 100%; min-height: 225px; max-height: 360px; object-fit: contain; padding: 0.65rem; display: block; }
  .paper-card__body { display: flex; flex-direction: column; padding: 1.4rem 1.5rem; }
  .paper-card__venue {
    margin: 0 0 0.6rem;
    color: var(--global-theme-color, #2a7ae2);
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
  }
  .paper-card h3 { font-size: 1.21rem; line-height: 1.37; margin: 0 0 0.8rem; }
  .paper-card__body > p:not(.paper-card__venue) { margin: 0 0 1.15rem; line-height: 1.65; color: var(--global-text-color); }
  .paper-card__links { display: flex; gap: 1.3rem; flex-wrap: wrap; margin-top: auto; font-size: 0.94rem; font-weight: 600; }
  #companions { align-items: center; }
  #companions h3 { margin-bottom: 0; }
  @media (max-width: 760px) {
    .paper-card { grid-template-columns: 1fr; }
    .paper-card__visual img { min-height: 0; aspect-ratio: auto; height: auto; }
    .paper-card__body { padding: 1.2rem; }
    #companions .paper-card__body + .paper-card__body { padding-top: 0; }
  }
</style>
