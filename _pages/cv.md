---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<style>
/* ── CV Hero — darker, tech-inspired ── */
.cv-hero {
  background: #164d3c;
  color: #d1fae5;
  padding: 2.2rem 2rem;
  border-radius: 8px;
  margin-bottom: 2rem;
  position: relative;
  overflow: hidden;
  border: 1px solid #10b981;
}


.cv-hero .cv-name {
  font-size: 1.5rem;
  font-weight: 800;
  color: #ffffff;
  letter-spacing: 1px;
  margin-bottom: 0.3rem;
  position: relative;
}
.cv-hero .cv-title {
  font-size: 1rem;
  color: #6ee7b7;
  font-weight: 500;
  margin-bottom: 0.15rem;
  position: relative;
}
.cv-hero .cv-affil {
  font-size: 0.88rem;
  color: #a7f3d0;
  position: relative;
}
.cv-hero .cv-contact {
  margin-top: 0.8rem;
  position: relative;
  font-size: 0.82rem;
  color: #a7f3d0;
}
.cv-hero .cv-contact a {
  color: #6ee7b7;
  text-decoration: none;
}
.cv-hero .cv-contact a:hover {
  text-decoration: underline;
}

/* ── Section header — left accent bar ── */
.cv-section {
  font-size: 1.05rem;
  font-weight: 700;
  color: #1a1a2e;
  padding: 0.5rem 0 0.5rem 1rem;
  margin: 2.2rem 0 1rem 0;
  border-left: 4px solid #059669;
  background: #f0f7f3;
  letter-spacing: 0.3px;
}

/* ── Timeline — compact, elegant ── */
.cv-timeline {
  position: relative;
  padding-left: 24px;
  margin: 0.8rem 0 1.5rem 0;
}
.cv-timeline::before {
  content: '';
  position: absolute;
  left: 6px;
  top: 6px;
  bottom: 6px;
  width: 1.5px;
  background: #d0d7de;
}
.cv-tl-item {
  position: relative;
  margin-bottom: 1rem;
  padding-bottom: 0.2rem;
}
.cv-tl-item::before {
  content: '';
  position: absolute;
  left: -21px;
  top: 7px;
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #065f46;
  border: 2px solid #fff;
  box-shadow: 0 0 0 1.5px #065f46;
}
.cv-tl-item.active::before {
  background: #1f883d;
  box-shadow: 0 0 0 1.5px #1f883d;
}
.cv-tl-item .tl-role {
  font-weight: 700;
  font-size: 0.9rem;
  color: #1a1a2e;
}
.cv-tl-item .tl-org {
  font-size: 0.84rem;
  color: #57606a;
}
.cv-tl-item .tl-date {
  display: inline-block;
  font-size: 0.72rem;
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  color: #656d76;
  background: #f6f8fa;
  border: 1px solid #d0d7de;
  border-radius: 12px;
  padding: 0.1rem 0.5rem;
  margin-top: 0.15rem;
}

/* ── Stat pills ── */
.cv-stats {
  display: flex;
  gap: 0.7rem;
  margin: 1rem 0 1.5rem 0;
  flex-wrap: wrap;
}
.cv-pill {
  flex: 1;
  min-width: 110px;
  background: #f6f8fa;
  border: 1px solid #d0d7de;
  border-radius: 6px;
  padding: 0.8rem 0.9rem;
  text-align: center;
  transition: border-color 0.2s;
}
.cv-pill:hover {
  border-color: #059669;
}
.cv-pill .pill-num {
  font-size: 1.4rem;
  font-weight: 800;
  color: #065f46;
  line-height: 1.2;
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
}
.cv-pill .pill-lbl {
  font-size: 0.7rem;
  color: #57606a;
  margin-top: 0.15rem;
  text-transform: uppercase;
  letter-spacing: 0.4px;
}

/* ── Research interest chips ── */
.ri-group {
  margin-bottom: 1rem;
}
.ri-group .ri-title {
  font-weight: 700;
  font-size: 0.88rem;
  color: #065f46;
  margin-bottom: 0.3rem;
}
.ri-group .ri-desc {
  font-size: 0.90rem;
  color: #57606a;
  line-height: 1.55;
  padding-left: 0.8rem;
  border-left: 2px solid #d0d7de;
}

/* ── Compact list card ── */
.cv-card {
  background: #fff;
  border: 1px solid #d0d7de;
  border-radius: 6px;
  padding: 1rem 1.2rem;
  margin-bottom: 0.8rem;
  transition: border-color 0.2s;
}
.cv-card:hover {
  border-color: #065f46;
}
.cv-card h4 {
  margin: 0 0 0.3rem 0;
  font-size: 0.9rem;
  color: #065f46;
}
.cv-card p, .cv-card li {
  font-size: 0.90rem;
  color: #57606a;
  line-height: 1.55;
}
.cv-card ul {
  margin: 0.3rem 0 0 0;
  padding-left: 1.2rem;
}
.cv-card li {
  margin-bottom: 0.2rem;
}

/* ── Tag badges ── */
.cv-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin: 0.5rem 0;
}
.cv-tag {
  display: inline-block;
  font-size: 0.75rem;
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  background: #f6f8fa;
  border: 1px solid #d0d7de;
  border-radius: 4px;
  padding: 0.2rem 0.55rem;
  color: #065f46;
  font-weight: 500;
}
.cv-tag-green {
  background: #dafbe1;
  border-color: #82e596;
  color: #116329;
}
.cv-tag-blue {
  background: #ddf4ff;
  border-color: #80ccff;
  color: #0550ae;
}
.cv-tag-purple {
  background: #eddeff;
  border-color: #c297ff;
  color: #5b21b6;
}
.cv-tag-amber {
  background: #fff8c5;
  border-color: #f5c543;
  color: #6f4e00;
}

/* ── Award items ── */
.award-item {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  padding: 0.5rem 0;
  border-bottom: 1px solid #f0f0f0;
  font-size: 0.85rem;
}
.award-item:last-child { border-bottom: none; }
.award-item .aw-year {
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  font-size: 0.76rem;
  color: #656d76;
  background: #f6f8fa;
  border: 1px solid #d0d7de;
  border-radius: 4px;
  padding: 0.15rem 0.4rem;
  white-space: nowrap;
  flex-shrink: 0;
}
.award-item .aw-text {
  color: #1a1a2e;
}

/* ── Funding table ── */
.fund-item {
  background: #fff;
  border: 1px solid #d0d7de;
  border-radius: 6px;
  padding: 0.8rem 1rem;
  margin-bottom: 0.6rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.5rem;
  transition: border-color 0.2s;
}
.fund-item:hover { border-color: #065f46; }
.fund-item .fund-name {
  font-size: 0.85rem;
  color: #065f46;
  font-weight: 600;
  flex: 1;
  min-width: 200px;
}
.fund-item .fund-detail {
  font-size: 0.78rem;
  color: #57606a;
}
.fund-item .fund-amount {
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  font-size: 0.82rem;
  font-weight: 700;
  color: #1f883d;
  white-space: nowrap;
}

/* ── Link grid ── */
.link-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 0.6rem;
  margin: 1rem 0;
}
@media (max-width: 600px) {
  .link-grid { grid-template-columns: 1fr 1fr; }
}
.link-card {
  background: #f6f8fa;
  border: 1px solid #d0d7de;
  border-radius: 6px;
  padding: 0.7rem 0.9rem;
  text-align: center;
  text-decoration: none;
  color: #065f46;
  font-size: 0.82rem;
  font-weight: 600;
  transition: border-color 0.2s, background 0.2s;
  display: block;
}
.link-card:hover {
  border-color: #065f46;
  background: #eef1f4;
  text-decoration: none;
}
.link-card .lc-icon {
  font-size: 1.2rem;
  display: block;
  margin-bottom: 0.2rem;
}
.link-card .lc-sub {
  font-size: 0.7rem;
  color: #57606a;
  font-weight: 400;
}

/* ── Footer ── */
.cv-footer {
  background: #164d3c;
  color: #a7f3d0;
  border-radius: 8px;
  padding: 1.2rem 1.5rem;
  margin-top: 2rem;
  text-align: center;
  font-size: 0.85rem;
  border: 1px solid #10b981;
}
.cv-footer a {
  color: #6ee7b7;
  text-decoration: none;
}
.cv-footer a:hover {
  text-decoration: underline;
}
.cv-footer .footer-quote {
  font-style: italic;
  color: #ecfdf5;
  margin-bottom: 0.5rem;
}
@media (max-width: 600px) {
  .cv-hero { padding: 1.4rem 1rem; }
  .cv-pill { min-width: 105px; }
  .cv-card { padding: 0.8rem; }
  .cv-tag { white-space: normal; overflow-wrap: anywhere; }
}
</style>

<!-- ═══════════ HERO ═══════════ -->
<div class="cv-hero">
  <div class="cv-name">Kun Sun 孙坤</div>
  <div class="cv-title">Tenured Full Professor of Computational Linguistics</div>
  <div class="cv-affil">Director, Institute of AI and Language Science · Tongji University, Shanghai</div>
  <div class="cv-affil">Principal Investigator, Tongji AI Center and Center for Digital Humanities</div>
  <div class="cv-contact">
    📧 <a href="mailto:kunsun@tongji.edu.cn">kunsun@tongji.edu.cn</a> · 🌐 <a href="https://kevsuncl.github.io">kevsuncl.github.io</a> · <a href="https://sfs.tongji.edu.cn/info/1025/1671.htm">Tongji University Profile</a> · <a href="{{ site.baseurl }}/files/Kun_Sun_Academic_CV.pdf">Download CV (PDF)</a>
  </div>
</div>

<!-- ═══════════ STATS ═══════════ -->
<div class="cv-stats">
  <div class="cv-pill">
    <div class="pill-num">40+</div>
    <div class="pill-lbl">International Journal Papers</div>
  </div>
  <div class="cv-pill">
    <div class="pill-num">10+</div>
    <div class="pill-lbl">Conference Papers</div>
  </div>
  <div class="cv-pill">
    <div class="pill-num">2</div>
    <div class="pill-lbl">ICLR 2027 Papers Accepted</div>
  </div>
  <div class="cv-pill">
    <div class="pill-num">3</div>
    <div class="pill-lbl">National Grants as PI</div>
  </div>
  <div class="cv-pill">
    <div class="pill-num">600K+</div>
    <div class="pill-lbl">Hugging Face Downloads</div>
  </div>
  <div class="cv-pill">
    <div class="pill-num">50+</div>
    <div class="pill-lbl">BA &amp; MA Theses Supervised</div>
  </div>
</div>

<!-- ═══════════ RESEARCH INTERESTS ═══════════ -->
<h2 class="cv-section">Research Interests</h2>

<p>My research examines how language and meaning are represented and processed in humans and AI systems. I combine machine learning and computational linguistics with cognitive experiments and quantitative analyses to explain language behaviour and develop better models of language and cognition.</p>

<div class="ri-group">
  <div class="ri-title">Natural Language Processing &amp; Machine Learning</div>
  <div class="ri-desc">Large language models, representation learning, mechanistic interpretability, semantic and pragmatic modelling, multilingual generalisation, neuro-symbolic reasoning, and speech representation learning.</div>
</div>

<div class="ri-group">
  <div class="ri-title">Computational Modelling of Language &amp; Cognition</div>
  <div class="ri-desc">Predictive and interpretable models of human language comprehension, reading, contextual semantic integration, and discourse processing; behavioural experiments, eye-tracking, EEG, and fMRI data analysis.</div>
</div>

<div class="ri-group">
  <div class="ri-title">Human–AI Cognitive Alignment &amp; Interpretability</div>
  <div class="ri-desc">Comparing model representations and response behaviour with human judgments and cognitive processes; cross-lingual and multimodal representations, affect, language understanding, and dissociations between internal representations and observable behaviour.</div>
</div>

<div class="ri-group">
  <div class="ri-title">Cognitively Grounded Artificial Intelligence</div>
  <div class="ri-desc">Using evidence from human cognition to improve model evaluation, reasoning, and language understanding; linguistic and cultural biases, grounded language feedback, and human-centred AI applications.</div>
</div>

<p><strong>Related research:</strong> Digital humanities, computational discourse analysis, corpus construction, historical language change, and knowledge modelling.</p>

<!-- ═══════════ ACADEMIC POSITIONS ═══════════ -->
<h2 class="cv-section">Academic Positions</h2>

<div class="cv-timeline">
  <div class="cv-tl-item active">
    <div class="tl-role">Director, Institute of AI and Language Science</div>
    <div class="tl-org">Tongji University, Shanghai</div>
    <span class="tl-date">11.2025 – present</span>
  </div>
  <div class="cv-tl-item active">
    <div class="tl-role">Tenured Full Professor of Computational Linguistics</div>
    <div class="tl-org">Tongji University, Shanghai</div>
    <span class="tl-date">09.2024 – present</span>
  </div>
  <div class="cv-tl-item active">
    <div class="tl-role">Principal Investigator, Shanghai Research Institute for Autonomous Intelligent Systems (Tongji AI Center)</div>
    <div class="tl-org">Tongji University · <a href="https://srias.tongji.edu.cn/">Research institute</a></div>
    <span class="tl-date">2025 – present</span>
  </div>
  <div class="cv-tl-item active">
    <div class="tl-role">Principal Investigator, Center for Digital Humanities</div>
    <div class="tl-org">Tongji University</div>
    <span class="tl-date">2025 – present</span>
  </div>
  <div class="cv-tl-item active">
    <div class="tl-role">Adjunct Professorial Research Fellow</div>
    <div class="tl-org">Fudan University, Shanghai</div>
    <span class="tl-date">03.2024 – present</span>
  </div>
  <div class="cv-tl-item">
    <div class="tl-role">Senior Scientist / Assistant Professor (Akademischer Rat)</div>
    <div class="tl-org">University of Tübingen, Germany</div>
    <span class="tl-date">10.2017 – 02.2025</span>
  </div>
  <div class="cv-tl-item">
    <div class="tl-role">Associate Professorial Research Fellow</div>
    <div class="tl-org">Zhejiang University, Hangzhou</div>
    <span class="tl-date">08.2016 – 08.2018</span>
  </div>
  <div class="cv-tl-item">
    <div class="tl-role">Associate Professor</div>
    <div class="tl-org">Zhejiang International Studies University, Hangzhou</div>
    <span class="tl-date">08.2013 – 08.2016</span>
  </div>
</div>

<!-- ═══════════ EDUCATION ═══════════ -->
<h2 class="cv-section">Education</h2>

<div class="cv-timeline">
  <div class="cv-tl-item">
    <div class="tl-role">Habilitation in Computational Linguistics (German professorial qualification)</div>
    <div class="tl-org">University of Tübingen, Germany</div>
    <span class="tl-date">06.2024</span>
  </div>
  <div class="cv-tl-item">
    <div class="tl-role">Ph.D. in Computational Linguistics</div>
    <div class="tl-org">East China Normal University, Shanghai</div>
    <span class="tl-date">09.2009 – 06.2012</span>
  </div>
  <div class="cv-tl-item">
    <div class="tl-role">M.A., Corpus Linguistics</div>
    <div class="tl-org">East China Normal University, Shanghai</div>
    <span class="tl-date">09.2004 – 07.2007</span>
  </div>
  <div class="cv-tl-item">
    <div class="tl-role">B.A., English Linguistics (minor: Statistics)</div>
    <div class="tl-org">Anhui Normal University, Wuhu</div>
    <span class="tl-date">09.2000 – 07.2004</span>
  </div>
</div>

**Other Academic Training:**
- 10th Fall School in Computational Linguistics, Stuttgart University (Sept 2019)
- European Summer School in Logic, Language and Information, University of Latvia (Aug 2019)
- Summer School of Tech & Media Communication, Open University & Cranfield University, U.K. (2014)
- Visiting PhD Student, Center for Chinese Languages, Peking University (02.2011 – 01.2012)
- Visiting Scholar, Dept. of Linguistics, University of Manchester, U.K. (09.2010 – 01.2011)

<!-- ═══════════ SELECTED PUBLICATIONS ═══════════ -->
<h2 class="cv-section">Selected Publications</h2>

<p><em>* indicates corresponding author.</em> Full list: <a href="{{ site.baseurl }}/publications/">Publications</a> · <a href="https://scholar.google.com/citations?user=zE_8aHUAAAAJ&amp;hl=en">Google Scholar</a></p>

**Selected Conference Papers:**

<div class="cv-card">
  <h4>ICLR (2027) <span class="cv-tag cv-tag-green">Accepted</span></h4>
  <p>Wang, R., &amp; <strong>Sun, K.*</strong> Post-Training Changes Replies to Emotional Messages While Measured Affect Representations Remain Stable. [<a href="https://openreview.net/forum?id=s1LKsHTyUa">OpenReview</a>]</p>
</div>

<div class="cv-card">
  <h4>ICLR (2027) <span class="cv-tag cv-tag-green">Accepted</span></h4>
  <p>Wang, R., &amp; <strong>Sun, K.*</strong> Beyond Lexical Alignment: Testing Cross-Lingual Colour Representations against Human Naming. [<a href="https://openreview.net/forum?id=N7Q7Lhbywj">OpenReview</a>]</p>
</div>

<div class="cv-card">
  <h4>Findings of EMNLP (2026)</h4>
  <p>Wang, R., <strong>Sun, K.*</strong>, &amp; Guo, Y. Polite but Misaligned: Evaluating LLM Politeness Judgments Against Human Pragmatic Norms. 26402–26421. [<a href="https://doi.org/10.18653/2026.findings-emnlp.1248">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>INTERSPEECH (2026)</h4>
  <p><strong>Sun, K.</strong>, &amp; Wang, R. Non-linear Effects of Semantic Relevance on Word Duration in Spontaneous Speech. 107–111. [<a href="https://doi.org/10.21437/Interspeech.2026-2730">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>INTERSPEECH (2026)</h4>
  <p>Wang, R., &amp; <strong>Sun, K.*</strong> Not Flat, But Disorganised: Prosodic and Segmental Divergence in Neural TTS. 2984–2988. [<a href="https://doi.org/10.21437/Interspeech.2026-1062">DOI</a>]</p>
</div>

**Selected Journal Papers:**

<div class="cv-card">
  <h4>PNAS (2022) <span class="cv-tag cv-tag-green">Featured by MIT Technology Review</span></h4>
  <p><strong>Sun, K.</strong> Colloquialization as a key factor in historical changes of rational and emotional words. 119(26), e2205563119. [<a href="https://doi.org/10.1073/pnas.2205563119">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>Cognition (2025)</h4>
  <p><strong>Sun, K.*</strong>, &amp; Liu, H. Attention-aware semantic relevance predicting Chinese sentence reading. 105991. [<a href="https://doi.org/10.1016/j.cognition.2024.105991">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>Neural Networks (2025)</h4>
  <p>Wang, R., &amp; <strong>Sun, K.*</strong> DSPy-based neural-symbolic pipeline to enhance spatial reasoning in LLMs. 193, 108022. [<a href="https://doi.org/10.1016/j.neunet.2025.108022">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>Neurocomputing (2026)</h4>
  <p><strong>Sun, K.*</strong>, &amp; Wang, R.* Breaking myths in LLM scaling and emergent abilities with a comprehensive statistical analysis. 670, 132542. [<a href="https://www.sciencedirect.com/science/article/pii/S092523122503214X">Article</a>]</p>
</div>

<div class="cv-card">
  <h4>Cognitive Science (2025)</h4>
  <p><strong>Sun, K.*</strong>, &amp; Wang, R.* Computational sentence-level metrics of reading speed and its ramifications for sentence comprehension. e70092. [<a href="https://doi.org/10.1111/cogs.70092">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>Cognitive Computation (2026)</h4>
  <p><strong>Sun, K.</strong>, Wang, R., &amp; Wu, Y. Affective profiles of figurative language: Cognitive and computational insights. 18, 115. [<a href="https://doi.org/10.1007/s12559-026-10648-w">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>IEEE Transactions on Cognitive and Developmental Systems (2026)</h4>
  <p><strong>Sun, K.</strong>, &amp; Wang, R.* Contextual semantic relevance predicting human visual attention. 18(5), 1355–1368. [<a href="https://doi.org/10.1109/TCDS.2026.3683873">DOI</a>]</p>
</div>

<div class="cv-card">
  <h4>Journal of Artificial Intelligence Research (2026) <span class="cv-tag cv-tag-green">Accepted</span></h4>
  <p><strong>Sun, K.</strong>, &amp; Wang, R. A novel dependency framework for enhancing discourse data analysis.</p>
</div>

<div class="cv-card">
  <h4>Linguistics (2026) <span class="cv-tag cv-tag-green">Accepted</span></h4>
  <p><strong>Sun, K.</strong>, Wang, R., &amp; Baayen, H. Semantic coherence predicts reading fixation durations across languages beyond surprisal and lexical factors.</p>
</div>

<div class="cv-card">
  <h4>Psychonomic Bulletin &amp; Review (2023)</h4>
  <p><strong>Sun, K.*</strong>, Wang, Q., &amp; Lu, X. An interpretable measure of semantic similarity for predicting eye movements in reading. 30, 1227–1242. [<a href="https://doi.org/10.3758/s13423-022-02240-8">DOI</a>]</p>
</div>

**Selected Preprints (not peer-reviewed):**

<div class="cv-card">
  <h4>Preprint (2026)</h4>
  <p><strong>Sun, K.</strong>, &amp; Wang, R. Sequential contextual fit predicts human behavioural and neural dynamics across domains. [<a href="https://arxiv.org/abs/2609.20179">arXiv</a>]</p>
</div>

<div class="cv-card">
  <h4>Preprint (2026)</h4>
  <p><strong>Sun, K.</strong>, &amp; Wang, R. Contextual semantic relevance and word surprisal predict N400 and P600 dynamics during naturalistic reading. [<a href="https://arxiv.org/abs/2607.04107">arXiv</a>]</p>
</div>

<div class="cv-card">
  <h4>Preprint (2026)</h4>
  <p><strong>Sun, K.</strong>, &amp; Wang, R. Contextual semantic relevance tracks fMRI BOLD responses during naturalistic speech comprehension. [<a href="https://arxiv.org/abs/2607.15856">arXiv</a>]</p>
</div>

<!-- ═══════════ GRANTS & FUNDING ═══════════ -->
<h2 class="cv-section">Grants & Funding</h2>

**As Principal Investigator:**

<div class="fund-item">
  <div>
    <div class="fund-name">National Social Science Fund of China (Key Project)</div>
    <div class="fund-detail">Cognitive-computational mechanisms of contextual semantic processing in Chinese · No. 26AYY010 · 2026</div>
  </div>
  <div class="fund-amount">RMB 350K</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">National Natural Science Foundation of China</div>
    <div class="fund-detail">Investigating the dissociation between representations and behaviour in large language models · No. 62512398 · 2025</div>
  </div>
  <div class="fund-amount">RMB 500K</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">National Social Science Fund of China</div>
    <div class="fund-detail">Investigating Chinese discourse structure through topic chain and event knowledge · No. 15CYY038 · 2015–2020</div>
  </div>
  <div class="fund-amount">RMB 200K</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">China Postdoctoral Science Foundation, Outstanding Fund</div>
    <div class="fund-detail">Computational-cognitive studies on run-on sentences in Chinese · No. 2018T110581 · 2017–2020</div>
  </div>
  <div class="fund-amount">RMB 150K</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">Social Science Fund of Zhejiang Province</div>
    <div class="fund-detail">The textual function of topic chains and its application in translation · No. 13NDYB145 · 2013–2015</div>
  </div>
  <div class="fund-amount">RMB 30K</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">Zhejiang Provincial Social Science Association</div>
    <div class="fund-detail">A computational approach to commas in Chinese texts · No. 2012N067 · 2012–2014</div>
  </div>
  <div class="fund-amount">RMB 9K</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">Education Fund of Zhejiang Province</div>
    <div class="fund-detail">"One-stop" English teaching platform via multimedia network · No. 2014SCG090 · 2012–2015</div>
  </div>
  <div class="fund-amount">RMB 5K</div>
</div>

**Collaborative Projects (Co-PI or Project Member):**

<p>Amounts below refer to the total project awards, not personal funding.</p>

<div class="fund-item">
  <div>
    <div class="fund-name">National Social Science Fund of China</div>
    <div class="fund-detail">Research on the complex structure of modern Chinese news discourse · No. 18BYY184 · 2018 · Co-PI</div>
  </div>
  <div class="fund-amount">RMB 200K</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">European Research Council (ERC) Advanced Project</div>
    <div class="fund-detail">Wide Incremental learning with Discrimination nEtworks · No. 742545 · Member</div>
  </div>
  <div class="fund-amount">€2.5M</div>
</div>

<div class="fund-item">
  <div>
    <div class="fund-name">European Research Council (ERC) Advanced Grant, SUBLIMINAL</div>
    <div class="fund-detail">Subliminal learning in the Mandarin lexicon · No. 101054902 · Project participant (University of Tübingen)</div>
  </div>
</div>

<!-- ═══════════ LEADERSHIP ═══════════ -->
<h2 class="cv-section">Academic Leadership &amp; Research Development</h2>
<ul>
  <li>Director, Institute of AI and Language Science, Tongji University: coordinate research initiatives, interdisciplinary collaboration and AI-related curriculum development.</li>
  <li>Lead the Language in Minds and Machines (LiMM) Lab, bringing together computational linguistics, cognitive science and machine learning.</li>
  <li>Principal investigator at the Tongji AI Center and Center for Digital Humanities; develop interdisciplinary research and doctoral training.</li>
  <li>Coordinate computing, quantitative methods and language technology teaching, and mentor early-career colleagues in research and curriculum development.</li>
</ul>

<!-- ═══════════ RESEARCH PROJECTS ═══════════ -->
<h2 class="cv-section">Selected Research Projects</h2>
<div class="cv-card">
  <h4>Human–AI Cognitive Alignment</h4>
  <p>Comparing machine representations and behaviour with human language, affect and pragmatic judgments. [<a href="https://openreview.net/forum?id=s1LKsHTyUa">ICLR 2027 paper</a>]</p>
</div>

<div class="cv-card">
  <h4>Representation Learning and Model Behaviour</h4>
  <p>Investigating the separation between learned features and response policies, including how model adaptation alters behaviour. [<a href="https://github.com/fivehills/Reevaluating-LLM-performance">Selected analysis code</a>]</p>
</div>

<div class="cv-card">
  <h4>Computational Models of Language Comprehension</h4>
  <p>Developing interpretable measures of contextual semantic processing and evaluating them with behavioural, eye-tracking, EEG and fMRI evidence. [<a href="https://doi.org/10.1016/j.cognition.2024.105991">Cognition paper</a>]</p>
</div>

<div class="cv-card">
  <h4>Multilingual Semantic and Speech Representations</h4>
  <p>Studying human colour naming, cross-language representations and computational speech processing. [<a href="https://openreview.net/forum?id=N7Q7Lhbywj">ICLR 2027 paper</a>]</p>
</div>

<div class="cv-card">
  <h4>AI for Language Learning and Assessment</h4>
  <p>Developing and evaluating automated essay scoring, writing feedback and language assessment methods. [<a href="https://huggingface.co/KevSun/IELTS_essay_scoring">Model</a>]</p>
</div>


<!-- ═══════════ SOFTWARE & TOOLS ═══════════ -->
<h2 class="cv-section">Open-Source Software, Models &amp; Research Data</h2>

<p>My publicly released Hugging Face models have received <strong>600,000+ cumulative downloads</strong> (December 2026). I also develop reusable research software, multilingual corpora and databases. Explore <a href="https://huggingface.co/KevSun">Hugging Face</a>, <a href="https://github.com/fivehills">GitHub</a> and the <a href="{{ site.baseurl }}/software/">Software &amp; Tools page</a>.</p>

<div class="cv-card">
  <h4>Language Models and Datasets</h4>
  <ul>
    <li><a href="https://huggingface.co/KevSun/Personality_LM">Personality_LM</a> — text-based personality analysis; associated <a href="https://huggingface.co/datasets/KevSun/bigfivepersonalities">Big Five dataset</a>.</li>
    <li><a href="https://huggingface.co/KevSun/IELTS_essay_scoring">IELTS essay scoring</a> and <a href="https://huggingface.co/KevSun/Engessay_grading_ML">multidimensional English essay grading</a> — automated writing assessment.</li>
    <li><a href="https://huggingface.co/KevSun/IELTS_essay_comments">IELTS essay comments</a> — language-model feedback for writing revision.</li>
    <li><a href="https://huggingface.co/KevSun/mentalhealth_LM">Mental-health text analysis model</a> — text classification for research.</li>
  </ul>
</div>

<div class="cv-card">
  <h4>Research Software and Data Repositories</h4>
  <ul>
    <li><a href="https://github.com/fivehills/Reevaluating-LLM-performance">Reevaluating LLM Performance</a> — statistical analysis of model scaling and benchmark performance.</li>
    <li><a href="https://github.com/fivehills/discourse-corpora-resources">Discourse Corpora Resources</a> — multilingual resources and PDTB-to-dependency conversion scripts.</li>
    <li><a href="https://github.com/fivehills/HisDisCon">Historical Discourse Connectives</a> — diachronic lexical and discourse datasets.</li>
    <li>Computational measures of contextual semantic relevance, discourse complexity and discourse network visualisation.</li>
    <li>Multilayer Chinese discourse corpus, multilingual discourse dependency resources and historical psychosemantic data.</li>
    <li>Chinese scientific and technological civilisation: database, knowledge graph, website and domain-specific model development.</li>
  </ul>
</div>

<!-- ═══════════ TEACHING ═══════════ -->
<h2 class="cv-section">Teaching &amp; Curriculum Development</h2>

<p>I independently designed, developed and taught my courses at Tongji University and the University of Tübingen. Teaching covers undergraduate and graduate levels, including programming, computational modelling, language science and AI. I am developing a Chinese-language introductory computational linguistics textbook for humanities and social science students.</p>

<div class="cv-card">
  <h4>Tongji University (Current &amp; Upcoming Teaching)</h4>
  <div class="cv-tags" style="margin-top: 0.4rem;">
    <span class="cv-tag cv-tag-blue">Introduction to Computational Linguistics</span>
    <span class="cv-tag cv-tag-blue">Advanced Natural Language Processing (Graduate)</span>
    <span class="cv-tag cv-tag-green">Large Language Models: Principles and Applications (Spring 2027 · Upcoming)</span>
    <span class="cv-tag cv-tag-blue">Methods in Language Sciences</span>
    <span class="cv-tag cv-tag-blue">Project-based Digital Humanities</span>
    <span class="cv-tag cv-tag-blue">Digital and Intelligent Humanities (Undergraduate)</span>
  </div>
</div>

<div class="cv-card">
  <h4>University of Tübingen (2019–2023)</h4>
  <p>Text Linguistics and Discourse Processes · Computational Models in Linguistic Research · Language Changes & Variations · Quantitative Methods in Experimental Linguistics · Transformer-Based Language Models</p>
</div>

<div class="cv-card">
  <h4>Zhejiang International Studies University (2013–2016)</h4>
  <p>Contrastive Analysis of Chinese and English · Computer-Aided Translation · Corpus Linguistics · Language and Society · English Reading & Writing</p>
</div>

<!-- ═══════════ RESEARCH SUPERVISION ═══════════ -->
<h2 class="cv-section">Doctoral &amp; Student Supervision</h2>
<ul>
  <li>Recruit and supervise PhD students through Tongji University and its interdisciplinary AI and digital humanities research centres.</li>
  <li>Co-supervised two doctoral dissertations; supervised approximately 50 undergraduate and master's theses.</li>
  <li>Mentor students in computational modelling, AI evaluation, language sciences and reproducible research.</li>
</ul>

<!-- ═══════════ INVITED TALKS ═══════════ -->
<h2 class="cv-section">Selected Invited Talks &amp; Keynotes</h2>
<ul>
  <li><strong>2023:</strong> Attention-aware sentence-level metrics predicting human sentence comprehension. Keynote, 5th China-Germany Intelligent Robotics Conference, Tübingen.</li>
  <li><strong>2019:</strong> A regression model for simulating and predicting the use of periods by Chinese natives. Invited keynote, Punctuation Seen Internationally, Regensburg.</li>
</ul>

<!-- ═══════════ AWARDS ═══════════ -->
<h2 class="cv-section">Awards & Achievements</h2>

<div class="award-item">
  <span class="aw-year">2016</span>
  <span class="aw-text"><strong>"Zhijiang Young Scholar of Social Sciences"</strong>, Zhejiang Province</span>
</div>
<div class="award-item">
  <span class="aw-year">2015–17</span>
  <span class="aw-text"><strong>"Advanced Research Worker" Award</strong>, Zhejiang International Studies University</span>
</div>
<div class="award-item">
  <span class="aw-year">2016</span>
  <span class="aw-text"><strong>Second Prize, "Teaching Achievement"</strong>, Zhejiang International Studies University</span>
</div>
<div class="award-item">
  <span class="aw-year">2014</span>
  <span class="aw-text"><strong>"Outstanding Teacher"</strong>, Zhejiang International Studies University</span>
</div>
<div class="award-item">
  <span class="aw-year">2010–12</span>
  <span class="aw-text"><strong>"National First Class Scholarship"</strong>, East China Normal University</span>
</div>

<!-- ═══════════ EDITORIAL & SERVICE ═══════════ -->
<h2 class="cv-section">Journal Editorial Roles & Academic Service</h2>

**Editorial Appointments:**
<div class="cv-tags" style="margin-bottom: 0.8rem;">
  <span class="cv-tag cv-tag-purple">Review Editor · Frontiers in Psychology</span>
  <span class="cv-tag cv-tag-purple">Editorial Board · Scientific Reports</span>
  <span class="cv-tag cv-tag-purple">Editorial Board · BMC Psychology</span>
  <span class="cv-tag cv-tag-purple">Editorial Board · Humanities and Social Sciences Communications</span>
</div>

**Conference Service:** Area Chair, ACL Rolling Review. Reviewer for major AI and NLP conferences, including ACL, EMNLP, ICLR, and ICML.

**Journal Reviewing:** Reviewer for 80+ international journals including *Nature Human Behaviour*, *Nature Communications*, *Psychological Science*, *Cognitive Science*, *Linguistics*, *Big Data & Society*, *PLOS ONE*, and *IEEE Access*.

**Research Evaluation:** Reviewer for national research funding bodies in China and Poland.

**Service:**
- Organized the International Morphological Processing Conference, Tübingen (Nov 2019)
- Organizer, Academic Forum, Zhejiang International Studies University (2013–2016)
- Temporary Coordinator, Collaborative Innovation Center, Zhejiang University (2016–2017)

<!-- ═══════════ TECHNICAL SKILLS ═══════════ -->
<h2 class="cv-section">Technical Skills</h2>

**Programming:**
<div class="cv-tags">
  <span class="cv-tag cv-tag-green">Python (advanced)</span>
  <span class="cv-tag cv-tag-green">R (advanced)</span>
  <span class="cv-tag cv-tag-green">PyTorch (advanced)</span>
  <span class="cv-tag cv-tag-green">LaTeX (advanced)</span>
  <span class="cv-tag cv-tag-green">Linux Shell (intermediate)</span>
  <span class="cv-tag cv-tag-blue">C (intermediate)</span>
  <span class="cv-tag cv-tag-blue">JavaScript (intermediate)</span>
  <span class="cv-tag cv-tag-blue">HTML (intermediate)</span>
</div>

**Machine Learning & Quantitative Methods:**
<div class="cv-tags">
  <span class="cv-tag cv-tag-green">LLM probing &amp; representation analysis</span>
  <span class="cv-tag cv-tag-green">Controlled model interventions</span>
  <span class="cv-tag cv-tag-green">Speech self-supervised learning</span>
  <span class="cv-tag cv-tag-green">Model adaptation &amp; evaluation</span>
  <span class="cv-tag cv-tag-blue">Mixed-effects regression</span>
  <span class="cv-tag cv-tag-blue">GAM / GAMM</span>
  <span class="cv-tag cv-tag-blue">Bayesian modelling</span>
  <span class="cv-tag cv-tag-blue">Time-series analysis</span>
</div>

**Experimental & Behavioural Methods:**
<div class="cv-tags">
  <span class="cv-tag cv-tag-purple">Eye-tracking</span>
  <span class="cv-tag cv-tag-purple">EEG / ERP analysis</span>
  <span class="cv-tag cv-tag-purple">fMRI data analysis</span>
  <span class="cv-tag cv-tag-purple">Electromagnetic Articulography</span>
  <span class="cv-tag cv-tag-purple">Online experiments</span>
  <span class="cv-tag cv-tag-purple">E-Prime</span>
</div>

**Natural Languages:**
<div class="cv-tags">
  <span class="cv-tag">Chinese (native)</span>
  <span class="cv-tag">English (fluent)</span>
  <span class="cv-tag">Japanese (intermediate)</span>
  <span class="cv-tag">German (intermediate)</span>
  <span class="cv-tag">Latin (preliminary)</span>
</div>

<!-- ═══════════ LINKS ═══════════ -->
<h2 class="cv-section">Professional Networks</h2>

<div class="link-grid">
  <a class="link-card" style="grid-column: 1 / -1;" href="{{ site.baseurl }}/files/Kun_Sun_Academic_CV.pdf">
    Download Academic CV (PDF)
    <span class="lc-sub">Printable academic curriculum vitae</span>
  </a>
  <a class="link-card" style="grid-column: 1 / -1;" href="https://sfs.tongji.edu.cn/info/1025/1671.htm">
    <span class="lc-icon">🏛️</span>Tongji University
    <span class="lc-sub">Official Faculty Profile</span>
  </a>
  <a class="link-card" href="https://scholar.google.com/citations?user=zE_8aHUAAAAJ&hl=en">
    <span class="lc-icon">📊</span>Google Scholar
    <span class="lc-sub">Publications & Citations</span>
  </a>
  <a class="link-card" href="https://orcid.org/0000-0001-9766-269X">
    <span class="lc-icon">🆔</span>ORCID
    <span class="lc-sub">0000-0001-9766-269X</span>
  </a>
  <a class="link-card" href="https://www.researchgate.net/profile/Kun_Sun15">
    <span class="lc-icon">🔬</span>ResearchGate
    <span class="lc-sub">Research Profile</span>
  </a>
  <a class="link-card" href="https://github.com/fivehills">
    <span class="lc-icon">💻</span>GitHub
    <span class="lc-sub">@fivehills</span>
  </a>
  <a class="link-card" href="https://huggingface.co/KevSun">
    <span class="lc-icon">🤗</span>Hugging Face
    <span class="lc-sub">@KevSun</span>
  </a>
  <a class="link-card" href="https://linkedin.com/in/kun-sun-mlds">
    <span class="lc-icon">🔗</span>LinkedIn
    <span class="lc-sub">kun-sun-mlds</span>
  </a>
</div>

<!-- ═══════════ FOOTER ═══════════ -->
<div class="cv-footer">
  📧 <a href="mailto:kunsun@tongji.edu.cn">kunsun@tongji.edu.cn</a> · 🌐 <a href="https://kevsuncl.github.io">kevsuncl.github.io</a>
</div>

---

*Last updated: December 2026*
