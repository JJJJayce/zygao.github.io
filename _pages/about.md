---
layout: home
permalink: /
excerpt: "AI algorithm engineering focused on large language models, Triton kernel generation, and performance evaluation."
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="hero" aria-labelledby="intro-title">
  <div class="hero-copy">
    <h1 id="intro-title">AI Algorithm<br>Engineer<span>.</span></h1>
    <p>I focus on how language models reason, how they run, and how to measure the trade-offs between quality and cost.</p>
    <a class="primary-link" href="#research">Explore technical focus <span aria-hidden="true">↘</span></a>
  </div>

  <figure class="kernel">
    <figcaption>
      <span class="kernel-title">Tiled matrix multiplication</span>
      <span class="formula" aria-label="C equals A times B">C = A × B</span>
    </figcaption>
    <div class="matrix-equation" aria-hidden="true">
      <div class="operand">
        <div class="matrix matrix-a"></div>
        <span>A / M × K</span>
      </div>
      <span class="operator">×</span>
      <div class="operand">
        <div class="matrix matrix-b"></div>
        <span>B / K × N</span>
      </div>
      <span class="operator">→</span>
      <div class="operand">
        <div class="matrix matrix-c"></div>
        <span>C / M × N</span>
      </div>
    </div>
    <p>For each output tile, accumulate products of the corresponding input tiles along K.</p>
  </figure>
</section>

<section id="research" class="section" aria-labelledby="focus-title">
  <h2 id="focus-title">Technical focus</h2>
  <div class="focus-grid">
    <article class="focus-card">
      <h3>Large language models</h3>
      <p>Language understanding and reasoning, with attention to how inference choices affect output quality, latency, and memory use.</p>
    </article>
    <article class="focus-card">
      <h3>Triton &amp; GPU kernels</h3>
      <p>Automated kernel generation and optimization, including tiling, memory access, and performance across tensor shapes and data types.</p>
    </article>
    <article class="focus-card">
      <h3>Data &amp; evaluation</h3>
      <p>Data mining and task-specific evaluation to surface hard examples, characterize failure modes, and make model comparisons reproducible.</p>
    </article>
  </div>
</section>

<section id="approach" class="section approach" aria-labelledby="approach-title">
  <h2 id="approach-title">Engineering approach</h2>
  <ol class="approach-list">
    <li><strong>Set the baseline</strong><span>Fix the workload, hardware, and precision before comparing variants.</span></li>
    <li><strong>Check correctness</strong><span>Compare against a reference and cover edge shapes and numerical tolerances.</span></li>
    <li><strong>Measure the trade-offs</strong><span>Report task quality alongside latency, throughput, and peak memory where relevant.</span></li>
  </ol>
</section>
