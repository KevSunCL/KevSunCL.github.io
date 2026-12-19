---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
/* ── Design tokens · Warm grey + brick red ── */
:root {
  --ink:        #2b2724;   /* 近黑暖褐 */
  --ink-soft:   #4a443e;
  --muted:      #8a8178;
  --accent:     #8c3a2b;   /* 砖红 / 赭石 */
  --accent-2:   #a8503f;
  --line:       #e7e2db;   /* 暖灰线条 */
  --surface:    #faf8f5;   /* 米白底 */
  --card-bg:    #ffffff;
}

/* ── Dark mode fallback ── */
@media (prefers-color-scheme: dark) {
  :root {
    --ink:        #ece7e1;
    --ink-soft:   #cbc4bb;
    --muted:      #9a9087;
    --accent:     #d98570;   /* 深色下砖红提亮，保证对比度 */
    --accent-2:   #e09a86;
    --line:       #3a352f;
    --surface:    #26231f;
    --card-bg:    #2b2724;
  }
  .hero-banner { background: transparent; }
}

/* ── Hero banner ── */
.hero-banner {
  background: var(--card-bg);
  color: var(--ink);
  padding: 1.6rem 0 1.4rem 0;
  margin-bottom: 1.6rem;
  border-bottom: 3px solid var(--accent);
}
.hero-banner h2 {
  margin: 0 0 0.35rem 0;
  font-size: 1.6rem;
  color: var(--ink);
  font-weight: 700;
  letter-spacing: 0.2px;
}
.hero-banner .hero-subtitle {
  font-size: 1.02rem;
  color: var(--accent);
  margin-bottom: 0.25rem;
  font-weight: 600;
}
.hero-banner .hero-affiliation {
  font-size: 0.9rem;
  color: var(--muted);
  line-height: 1.5;
}
.hero-banner .hero-affiliation a { color: var(--accent); }

/* ── Quick links ── */
.quick-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 1rem 0 0 0;
}
.quick-links a {
  font-size: 0.82rem;
  color: var(--ink-soft);
  border: 1px solid var(--line);
  border-radius: 4px;
  padding: 0.3rem 0.75rem;
  text-decoration: none;
  transition: border-color 0.2s, color 0.2s;
}
.quick-links a:hover { border-color: var(--accent); color: var(--accent); }

/* ── Research cards ── */
.research-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.9rem;
  margin: 1.2rem 0 1.5rem 0;
}
@media (max-width: 700px) {
  .research-grid { grid-template-columns: 1fr; }
}
.research-card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 6px;
  padding: 1.1rem 1.25rem;
  transition: border-color 0.2s, box-shadow 0.2s;
}
.research-card:hover {
  border-color: var(--accent-2);
  box-shadow: 0 2px 10px rgba(140,58,43,0.07);
}
.research-card h4 {
  margin: 0 0 0.45rem 0;
  font-size: 0.98rem;
  color: var(--accent);
  font-weight: 700;
  padding-bottom: 0.3rem;
  border-bottom: 1px solid var(--line);
}
.research-card p {
  margin: 0;
  font-size: 0.86rem;
  color: var(--ink-soft);
  line-height: 1.55;
}

/* ── Timeline ── */
.timeline {
  position: relative;
  padding-left: 26px;
  margin: 1rem 0 1.5rem 0;
}
.timeline::before {
  content: '';
  position: absolute;
  left: 7px;
  top: 4px;
  bottom: 4px;
  width: 2px;
  background: var(--line);
}
.timeline-item {
  position: relative;
  margin-bottom: 1rem;
}
.timeline-item::before {
  content: '';
  position: absolute;
  left: -23px;
  top: 5px;
  width: 11px;
  height: 11px;
  border-radius: 50%;
  background: var(--card-bg);
  border: 2px solid var(--muted);
}
.timeline-item.current::before {
  background: var(--accent);
  border-color: var(--accent);
}
.timeline-item .tl-title {
  font-weight: 700;
  font-size: 0.92rem;
  color: var(--ink);
}
.timeline-item .tl-detail {
  font-size: 0.83rem;
  color: var(--muted);
}

/* ── Editorial badges ── */
.badge-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 0.8rem 0 1.4rem 0;
}
.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 4px;
  padding: 0.4rem 0.85rem;
  font-size: 0.82rem;
  color: var(--ink-soft);
  font-weight: 500;
}
.badge .badge-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: var(--accent);
  flex-shrink: 0;
}

/* ── Section title accent ── */
.section-title {
  font-size: 1.12rem;
  color: var(--accent);
  border-bottom: 2px solid var(--line);
  padding-bottom: 0.35rem;
  margin: 2.2rem 0 1rem 0;
  font-weight: 700;
  letter-spacing: 0.2px;
}
/* Research illustrations */
.research-figures {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
  margin: 1.2rem 0 2rem;
}

.research-figure {
  margin: 0;
  padding: 0.65rem;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 6px;
  min-width: 0;
}

.research-figure img {
  display: block;
  width: 100%;
  aspect-ratio: 2 / 1;
  object-fit: contain;
  border-radius: 4px;
}

.research-figure figcaption {
  margin-top: 0.65rem;
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--ink-soft);
  text-align: center;
  line-height: 1.4;
}

@media (max-width: 700px) {
  .research-figures {
    grid-template-columns: 1fr;
  }
}
/* ── Publication list ── */
.pub-list {
  list-style: none;
  padding: 0;
  margin: 1rem 0 0.5rem 0;
}
.pub-list li {
  position: relative;
  font-size: 0.88rem;
  color: var(--ink-soft);
  line-height: 1.5;
  border-left: 2px solid var(--line);
  margin-left: 2px;
  padding-left: 1rem;
  padding-bottom: 0.9rem;
}
.pub-list li::before {
  content: '';
  position: absolute;
  left: -5px;
  top: 6px;
  width: 8px; height: 8px;
  border-radius: 50%;
  background: var(--accent);
}
.pub-list .pub-venue { color: var(--accent); font-weight: 600; }
.pub-list a { color: var(--ink); text-decoration: underline; text-decoration-color: var(--line); }
.pub-list a:hover { text-decoration-color: var(--accent); }

/* ── CTA box ── */
.cta-box {
  background: var(--surface);
  border: 1px solid var(--line);
  border-left: 3px solid var(--accent);
  border-radius: 6px;
  padding: 1.1rem 1.4rem;
  margin-top: 2rem;
}
.cta-box p {
  margin: 0;
  font-size: 0.9rem;
  color: var(--ink-soft);
  line-height: 1.65;
}
.cta-box p b { color: var(--accent); }
</style>


I am a **Professor of Computational Linguistics** and **Director of the Institute of AI and Language Science** at Tongji University. My research investigates **how language and contextual meaning are represented and processed in human and artificial intelligence**, bridging computational linguistics, cognitive science, and AI.

My work combines large language models and computational modeling with behavioral and cognitive-neuroscience methods—including eye-tracking, EEG, and fMRI—to study language comprehension and representation across humans and machines. A central aim is to develop **interpretable computational measures** that connect linguistic structure and context with machine representations and human behavioral and neural dynamics. More broadly, I seek to build a **cognitively grounded science of language and AI**, using insights from human cognition to understand, evaluate, and improve artificial intelligence.

I am also a **Principal Investigator** at the [Shanghai Research Institute for Autonomous Intelligent Systems (Tongji AI Center)](https://srias.tongji.edu.cn/) and the **Center for Digital Humanities** at Tongji University.

> **I am actively recruiting PhD students.** Prospective students interested in NLP, computational cognitive modeling, or human–AI alignment are warmly encouraged to get in touch.

<!-- ═══════════ RESEARCH FOCUS ═══════════ -->
<div class="section-title">Research Focus</div>

My research is organized around four interconnected directions:

<div class="research-grid">

  <div class="research-card">
    <h4>Natural Language Processing</h4>
    <p>
      Investigating the linguistic, pragmatic, and reasoning capabilities of large
      language models—including their internal representations, contextual
      generalization, and mechanisms of language understanding—alongside work on
      speech and multimodal processing.
    </p>
  </div>

  <div class="research-card">
    <h4>Computational Modeling of Human Cognition</h4>
    <p>
      Developing interpretable computational models of language comprehension,
      prediction, semantic integration, and discourse processing, grounded in
      behavioral, eye-tracking, EEG, and fMRI evidence.
    </p>
  </div>

  <div class="research-card">
    <h4>Cognitive Alignment between Human and AI</h4>
    <p>
      Comparing human behavioral and neural dynamics with the representations and
      computations of artificial models to identify where human and machine
      language processing converge and diverge.
    </p>
  </div>

  <div class="research-card">
    <h4>Cognitively Grounded Artificial Intelligence</h4>
    <p>
      Using insights from human language and cognition to evaluate and improve AI
      systems—assessing linguistic competence, cognitive and cultural biases, and
      human alignment, and translating these into responsible applications.
    </p>
  </div>

</div>

<style>
.research-figures {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.8rem;
  margin: 0.8rem 0 1.5rem;
  align-items: center;
}

.research-figure {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
  box-shadow: none;
  min-width: 0;
}

.research-figure a,
.research-figure a:hover {
  display: block;
  border: none;
  background: transparent;
  box-shadow: none;
  text-decoration: none;
}

.research-figure img {
  display: block;
  width: 100%;
  aspect-ratio: 2.3 / 1;
  object-fit: contain;
  border: none;
  border-radius: 3px;
  box-shadow: none;
}

@media (max-width: 700px) {
  .research-figures {
    grid-template-columns: 1fr;
    gap: 0.6rem;
  }
}
</style>

<!-- Research illustrations -->
<div class="research-figures">

  <figure class="research-figure">
    <a href="{{ site.baseurl }}/images/computational_cognition1.png"
       target="_blank" rel="noopener">
      <img src="{{ site.baseurl }}/images/computational_cognition1.png"
           alt="" loading="lazy">
    </a>
  </figure>

  <figure class="research-figure">
    <a href="{{ site.baseurl }}/images/cognitive_alignment1.png"
       target="_blank" rel="noopener">
      <img src="{{ site.baseurl }}/images/cognitive_alignment1.png"
           alt="" loading="lazy">
    </a>
  </figure>

  <figure class="research-figure">
    <a href="{{ site.baseurl }}/images/cognitive_inspired_ai1.png"
       target="_blank" rel="noopener">
      <img src="{{ site.baseurl }}/images/cognitive_inspired_ai1.png"
           alt="" loading="lazy">
    </a>
  </figure>

</div>

<!-- ═══════════ CAREER TIMELINE ═══════════ -->
<div class="section-title">Academic Positions</div>

<div class="timeline">
  <div class="timeline-item current">
    <div class="tl-title">Full Tenured Professor &amp; Institute Director</div>
    <div class="tl-detail">Tongji University · Institute of AI and Language Science · 2025–present</div>
  </div>
  <div class="timeline-item">
    <div class="tl-title">Habilitation (German Professorship Qualification)</div>
    <div class="tl-detail">University of Tübingen · 2024</div>
  </div>
  <div class="timeline-item">
    <div class="tl-title">Assistant Professor &amp; Senior Research Scientist</div>
    <div class="tl-detail">University of Tübingen · 2017–2025</div>
  </div>
</div>

<!-- ═══════════ RESEARCH FUNDING ═══════════ -->
<div class="section-title">Research Funding</div>

I have led and participated in **multiple national research grants**, including projects funded by national science foundations, supporting my research on computational language, cognition, and AI.

<!-- ═══════════ SELECTED PUBLICATIONS ═══════════ -->
<div class="section-title">Selected Publications</div>

<p style="font-size:0.86rem;color:var(--muted);margin-bottom:0.3rem;">
A full list is available on my <a href="https://KevSunCL.github.io/publications/" style="color:var(--accent);">publications page</a> and <a href="https://scholar.google.com/citations?user=zE_8aHUAAAAJ&hl=en" style="color:var(--accent);">Google Scholar</a>.
</p>

<ul class="pub-list">
  <li>
    <b>Sun, K.</b> (2022). Colloquialization as a key factor in historical changes of rational and emotional words.
    <span class="pub-venue">Proceedings of the National Academy of Sciences (PNAS)</span>, 119(26), e2205563119.
    <em>★ Featured by MIT Technology Review</em>
    [<a href="https://doi.org/10.1073/pnas.2205563119">DOI</a>]
  </li>
  <li>
    Wang, R., &amp; <b>Sun, K*.</b> (2027). Post-Training Changes Replies to Emotional Messages While Measured Affect Representations Remain Stable.
    <span class="pub-venue">International Conference on Learning Representations (ICLR 2027)</span>.
    <strong style="color: #247a42;">Accepted</strong>
    [<a href="https://openreview.net/forum?id=s1LKsHTyUa">OpenReview</a>]
  </li>
  <li>
    Wang, R., &amp; <b>Sun, K*.</b> (2027). Beyond Lexical Alignment: Testing Cross-Lingual Colour Representations against Human Naming.
    <span class="pub-venue">International Conference on Learning Representations (ICLR 2027)</span>.
    <strong style="color: #247a42;">Accepted</strong>
    [<a href="https://openreview.net/forum?id=N7Q7Lhbywj">OpenReview</a>]
  </li>
  <li>
    <b>Sun, K.</b>, &amp; Liu, H. (2025). Attention-aware semantic relevance predicting Chinese sentence reading.
    <span class="pub-venue">Cognition</span>, 105991.
    [<a href="https://doi.org/10.1016/j.cognition.2024.105991">DOI</a>]
  </li>
  <li>
    Wang, R., &amp; <b>Sun, K.</b> (2025). DSPy-based neural–symbolic pipeline to enhance spatial reasoning in LLMs.
    <span class="pub-venue">Neural Networks</span>, 193, 108022.
    [<a href="https://doi.org/10.1016/j.neunet.2025.108022">DOI</a>]
  </li>
  <li>
    Wang, R., <b>Sun, K*.</b>, &amp; Guo, Y. (2026). Polite but Misaligned: Evaluating LLM Politeness Judgments Against Human Pragmatic Norms.
    <span class="pub-venue">Findings of EMNLP 2026</span>, 26402–26421.
    [<a href="https://doi.org/10.18653/2026.findings-emnlp.1248">DOI</a>]
  </li>
  <li>
    <b>Sun, K.</b>, &amp; Wang, R. (2025). Attention-aware measures of semantic relevance for predicting human reading behavior.
    <span class="pub-venue">Linguistics</span>.
  </li>
  <li>
    <b>Sun, K.</b>, Wang, R., &amp; Wu, Y. (2026). Affective profiles of figurative language: Cognitive and computational insights.
    <span class="pub-venue">Cognitive Computation</span>, 18:115.
    [<a href="https://doi.org/10.1007/s12559-026-10648-w">DOI</a>]
  </li>
</ul>

<p style="font-size: 0.85em; color: #666;">
  * Corresponding author
</p>

<!-- ═══════════ JOURNAL EDITORIAL ROLES ═══════════ -->
<div class="section-title">Journal Editorial Roles</div>

<div class="badge-row">
  <span class="badge"><span class="badge-dot"></span>Review Editor · Frontiers in Psychology</span>
  <span class="badge"><span class="badge-dot"></span>Editorial Board · Scientific Reports (Nature)</span>
  <span class="badge"><span class="badge-dot"></span>Editorial Board · Humanities and Social Sciences Communications (Nature)</span>
  <span class="badge"><span class="badge-dot"></span>Editorial Board · BMC Psychology</span>
</div>

<!-- ═══════════ IMPACT & RECOGNITION ═══════════ -->
<div class="section-title">Impact &amp; Recognition</div>

My research comprises **60+ publications**, including **40+ peer-reviewed journal articles** in top-tier international venues—such as *PNAS*, *Cognition*, *Cognitive Science*, *Cognitive Computation*, *Linguistics*, and *Neural Networks*—together with **10+ papers** at leading AI conferences including *ACL*, *EMNLP*, *Interspeech*, and *ICLR*, and **10+ articles** in top Chinese CSSCI journals such as *中国语文* and *当代语言学*. Several of my Chinese publications have been reprinted in *人大复印资料* and *中国社会科学文摘*, and my work has been featured in **MIT Technology Review**.

<!-- ═══════════ TECHNICAL EXPERTISE ═══════════ -->
<div class="section-title">Technical Expertise</div>

**Programming:** Python and R (advanced); PyTorch (advanced); C and Linux Shell (intermediate).

**Methods:** Statistical modeling · GAMMs · Bayesian methods · Deep learning · LLM probing and representation analysis · Speech self-supervised learning.

**Experimental methods:** Eye-tracking · EEG · fMRI · Online experiments.

**Languages:** Chinese (native) · English (fluent) · German (intermediate) · Japanese (intermediate).

<!-- ═══════════ CURRENT PROJECTS ═══════════ -->
<div class="section-title">Current Projects</div>

- **Cognitive modeling of human language and information processing** — investigating how contextual semantic relevance and sequential contextual fit contribute to human language comprehension and information processing, drawing on behavioral, eye-tracking, and brain-response data.
- **Computational approaches to linguistic structure** — developing computational methods to investigate linguistic structure across multiple levels, from words and sentences to discourse.
- **Representations and behavior in large language models** — comparing internal representations and observable behavior in LLMs, examining where they converge and diverge across tasks and contexts.
- **Cognitive alignment between LLMs and humans** — investigating how LLMs align with human cognitive processes, judgments, and patterns of language understanding.
- **Cognitively inspired intelligent system development** — integrating insights from human cognition into the design and development of intelligent systems, including personality-focused models and automated language assessment.

<!-- ═══════════ CONTACT CTA ═══════════ -->
<div class="cta-box">
  <p>I welcome discussions on research collaborations, PhD student supervision, and applications of computational linguistics, AI, and cognitive computation. Feel free to reach out at <b>kunsun [at] tongji.edu.cn</b>.</p>
</div>
