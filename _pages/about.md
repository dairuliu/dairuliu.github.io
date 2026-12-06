---
layout: minimal-light-home
permalink: /
title: "Dairu Liu"
excerpt: "Dairu Liu's personal homepage"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

<section id="about" class="home-hero">
  <div class="hero-copy">
    <div class="hero-eyebrow">
      <span class="hero-dot" aria-hidden="true"></span>
      <span>Incoming Ph.D. @ PKU EPIC Lab &middot; Intern @ GALBOT</span>
    </div>
    <h1>Dairu Liu<span class="hero-name-cn">刘岱儒</span></h1>
    <p class="hero-tagline">Humanoid Loco-Manipulation &middot; System 2 &middot; System 1 &middot; System 0</p>
    <div class="hero-bio">
      <p>
        I am a senior undergraduate majoring in Software Engineering at <strong>Nankai University</strong> and an incoming Ph.D. student at <a href="https://pku-epic.github.io" target="_blank" rel="noopener"><strong>EPIC Lab</strong></a>, <strong>Peking University</strong>, advised by Prof. <a href="https://hughw19.github.io" target="_blank" rel="noopener"><strong>He Wang</strong></a>.
      </p>
      <p>
        Currently, I work on humanoid robotics as a research intern at <a href="https://www.galbot.com" target="_blank" rel="noopener"><img class="bio-icon" src="{{ base_path }}/images/icons/galbot.png" alt="" width="15" height="15"><strong>GALBOT</strong></a>, advised by Prof. <a href="https://hughw19.github.io" target="_blank" rel="noopener"><strong>He Wang</strong></a> and Prof. <a href="https://ericyi.github.io" target="_blank" rel="noopener"><strong>Li Yi</strong></a>. Previously, I was a research intern at <strong>THUNLP, Tsinghua University</strong>, studying multimodal reasoning with Prof. <a href="https://lpeng.net" target="_blank" rel="noopener"><strong>Peng Li</strong></a> and Prof. <a href="https://nlp.csai.tsinghua.edu.cn/~ly/" target="_blank" rel="noopener"><strong>Yang Liu</strong></a>.
      </p>
      <p>
        At GALBOT, I explore humanoid robot learning across <strong>System 2 reasoning</strong>, <strong>System 1 VLA/WAM policies</strong>, and <strong>System 0 whole-body control</strong>&mdash;spanning frontier-scale VLA models, <strong>AstraBrain-WBC</strong> as a whole-body control foundation model and low-level cerebellum, and <strong>human egocentric data</strong> for humanoid learning.
      </p>
      <p class="hero-note">
        Feel free to reach out if you are interested in my work or would like to chat about any topic.
      </p>
    </div>
    <div class="hero-actions" aria-label="Profile links">
      <a class="hero-pill hero-pill-primary" href="{{ base_path }}/files/DairuLiu_CV.pdf" target="_blank" rel="noopener">
        <i class="fas fa-file-alt" aria-hidden="true"></i>
        <span>Curriculum Vitae</span>
      </a>
      <a class="hero-pill" href="https://scholar.google.com/citations?user=DY5lKFcAAAAJ&amp;hl=en" target="_blank" rel="noopener">
        <i class="ai ai-google-scholar" aria-hidden="true"></i>
        <span>Google Scholar</span>
      </a>
      <a class="hero-pill" href="https://github.com/dairuliu" target="_blank" rel="noopener">
        <i class="fab fa-github" aria-hidden="true"></i>
        <span>GitHub</span>
      </a>
      <a class="hero-pill" href="mailto:ironmt00@gmail.com">
        <i class="fas fa-envelope" aria-hidden="true"></i>
        <span>Email</span>
      </a>
      <a class="hero-pill" href="{{ base_path }}/images/wechat.jpg" data-wechat-trigger>
        <i class="fab fa-weixin" aria-hidden="true"></i>
        <span>WeChat</span>
      </a>
    </div>
  </div>
  <aside class="hero-portrait">
    <img src="{{ base_path }}/images/profile.png" alt="Dairu Liu" fetchpriority="high">
    <div class="hero-portrait-meta">
      <div>Beijing, China</div>
      <div><a href="mailto:ironmt00@gmail.com">ironmt00@gmail.com</a></div>
    </div>
  </aside>
</section>

<section id="framework" class="home-section">
  <div class="section-header">
    <h2>Research Stack</h2>
    <p class="section-subtitle">Coordinated learning across reasoning, visuomotor policies, and whole-body physical control. Click a layer to filter publications.</p>
  </div>
  <div class="stack-shell">
    <div class="stack-grid">
      <div class="stack-card" role="button" tabindex="0" data-jump-filter="system2">
        <div class="stack-card-top">
          <span class="stack-tag stack-tag-s2">System 2</span>
          <span class="stack-layer-hint">Cognition</span>
        </div>
        <h3>Reasoning &amp; Agent Harness</h3>
        <p>Multimodal reasoning, frontier VLMs as embodied policies, physical recursive self-improvement, and automated robotic harnesses.</p>
        <div class="stack-card-foot">
          <span>5 papers</span>
          <span>Filter &rarr;</span>
        </div>
      </div>
      <div class="stack-arrow" aria-hidden="true">&rarr;</div>
      <div class="stack-card" role="button" tabindex="0" data-jump-filter="system1">
        <div class="stack-card-top">
          <span class="stack-tag stack-tag-s1">System 1</span>
          <span class="stack-layer-hint">Policy</span>
        </div>
        <h3>VLA / WAM &amp; Motion Policies</h3>
        <p>Scaling frontier-backbone VLA models, progressive Action&ndash;Language&ndash;Vision whole-body policies, and human egocentric data.</p>
        <div class="stack-card-foot">
          <span>2 papers</span>
          <span>Filter &rarr;</span>
        </div>
      </div>
      <div class="stack-arrow" aria-hidden="true">&rarr;</div>
      <div class="stack-card" role="button" tabindex="0" data-jump-filter="system0">
        <div class="stack-card-top">
          <span class="stack-tag stack-tag-s0">System 0</span>
          <span class="stack-layer-hint">Execution</span>
        </div>
        <h3>Whole-Body Control</h3>
        <p>Zero-shot humanoid motion tracking, human-aligned evaluation rewards, data-centric motion selection, and AstraBrain-WBC.</p>
        <div class="stack-card-foot">
          <span>3 papers</span>
          <span>Filter &rarr;</span>
        </div>
      </div>
    </div>
    <div class="stack-loop">
      <span class="stack-loop-label">CLOSED-LOOP GROUNDING</span>
      <div class="stack-loop-items">
        <span>Egocentric Human Data</span>
        <span>&middot;</span>
        <span>Execution-Grounded Actions</span>
        <span>&middot;</span>
        <span>Sim-to-Real Humanoid Deployment</span>
      </div>
    </div>
  </div>
</section>

<section id="publications" class="home-section">
  <div class="section-header section-header-split">
    <div>
      <h2>Publications &amp; Preprints</h2>
      <p class="section-subtitle">* Equal contribution; &dagger; Corresponding author.</p>
    </div>
    <div class="pub-filter-bar" role="group" aria-label="Filter publications by system layer">
      <button type="button" class="pub-filter-btn is-active" data-pub-filter="all" aria-pressed="true">
        <span>All</span>
        <span class="pub-filter-count">10</span>
      </button>
      <button type="button" class="pub-filter-btn" data-pub-filter="system2" aria-pressed="false">
        <span>System 2</span>
        <span class="pub-filter-count">5</span>
      </button>
      <button type="button" class="pub-filter-btn" data-pub-filter="system1" aria-pressed="false">
        <span>System 1</span>
        <span class="pub-filter-count">2</span>
      </button>
      <button type="button" class="pub-filter-btn" data-pub-filter="system0" aria-pressed="false">
        <span>System 0</span>
        <span class="pub-filter-count">3</span>
      </button>
    </div>
  </div>

  <div class="pub-list">
    <article class="pub-card" data-category="system2">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/astra_embodied_teaser.png" alt="GPT-6 Astra embodied policy evaluation" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill is-preprint">Tech Report &middot; 2026</span>
          <span class="pub-sys-pill is-s2">System 2</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2609.38537" target="_blank" rel="noopener">Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies</a></h3>
        <p class="pub-authors">Galbot Team (including <strong>Dairu Liu</strong>)</p>
        <p class="pub-venue-full">Technical Report, 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2609.38537" target="_blank" rel="noopener">Paper</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system0">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/humantracker_teaser.png" alt="HumanTracker teaser" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill">ECCV 2026</span>
          <span class="pub-sys-pill is-s0">System 0</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2608.13555" target="_blank" rel="noopener">HumanTracker: Towards Comprehensive and Human-Aligned Motion Tracking Benchmark</a></h3>
        <p class="pub-authors"><strong>Dairu Liu*</strong>, Zekun Qi*, Jiayu Zeng*, Ruixi Yu, Yu Guan, Yintianrun Zhang, Xuchuan Chen, Sikai Liang, Zekai Li, Chenghuai Lin, Xinqiang Yu, Wenyao Zhang, He Wang&dagger;, Li Yi&dagger;</p>
        <p class="pub-venue-full">European Conference on Computer Vision (ECCV), 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2608.13555" target="_blank" rel="noopener">Paper</a>
          <a href="https://dairuliu.github.io/humantracker/" target="_blank" rel="noopener">Project</a>
          <a href="https://github.com/GalaxyGeneralRobotics/HumanTracker" target="_blank" rel="noopener">Code</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system0">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/H-GPT.png" alt="Humanoid-GPT teaser" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill">CVPR 2026</span>
          <span class="pub-sys-pill is-s0">System 0</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2606.03985" target="_blank" rel="noopener">Humanoid-GPT: Scaling Data and Structure for Zero-Shot Motion Tracking</a></h3>
        <p class="pub-authors">Zekun Qi*, Xuchuan Chen*, <strong>Dairu Liu*</strong>, Chenghuai Lin*, Yunrui Lian, Sikai Liang, Zhikai Zhang, Yu Guan, Jilong Wang, Wenyao Zhang, Xinqiang Yu, He Wang&dagger;, Li Yi&dagger;</p>
        <p class="pub-venue-full">IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2606.03985" target="_blank" rel="noopener">Paper</a>
          <a href="https://qizekun.github.io/Humanoid-GPT" target="_blank" rel="noopener">Project</a>
          <a href="https://github.com/GalaxyGeneralRobotics/Humanoid-GPT" target="_blank" rel="noopener">Code</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system2">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/esc4d.png" alt="4D Escape Room teaser" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill">EMNLP 2026</span>
          <span class="pub-sys-pill is-s2">System 2</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2603.15467" target="_blank" rel="noopener">Evaluating Time Awareness and Cross-modal Active Perception of Large Models via 4D Escape Room Task</a></h3>
        <p class="pub-authors">Yurui Dong*, Ziyue Wang*, <strong>Dairu Liu*</strong>, Shuyun Lu*, Xuechen Liu*, Fuwen Luo, Peng Li&dagger;, Yang Liu&dagger;</p>
        <p class="pub-venue-full">Conference on Empirical Methods in Natural Language Processing (EMNLP), 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2603.15467" target="_blank" rel="noopener">Paper</a>
          <a href="https://github.com/THUNLP-MT/EscapeCraft-4D" target="_blank" rel="noopener">Project</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system2">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/vat.png" alt="Visual Abstract Thinking teaser" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill">NeurIPS 2025 WS</span>
          <span class="pub-sys-pill is-s2">System 2</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2505.20164" target="_blank" rel="noopener">Thinking with Visual Abstract: Enhancing Multimodal Reasoning via Visual Abstraction</a></h3>
        <p class="pub-authors"><strong>Dairu Liu*</strong>, Ziyue Wang*, Minyuan Ruan*, Fuwen Luo, Chi Chen, Peng Li&dagger;, Yang Liu&dagger;</p>
        <p class="pub-venue-full">NeurIPS 2025 Workshop.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2505.20164" target="_blank" rel="noopener">Paper</a>
          <a href="https://github.com/THUNLP-MT/VAT" target="_blank" rel="noopener">Project</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system1">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/scalevla_teaser.jpg" alt="ScaleVLA teaser" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill is-preprint">Preprint &middot; 2026</span>
          <span class="pub-sys-pill is-s1">System 1</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2611.21607" target="_blank" rel="noopener">ScaleVLA: Scaling Vision-Language-Action Models to 552 Billion Parameters</a></h3>
        <p class="pub-authors">Ruixi Yu*, <strong>Dairu Liu*</strong>, Xuchuan Chen*, Zekun Qi*, Zekai Li, Zhuo Cao, Luyang Niu, Yingsheng Zhang, Sikai Liang, Ke Fan, He Wang&dagger;, Li Yi&dagger;</p>
        <p class="pub-venue-full">Preprint, 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2611.21607" target="_blank" rel="noopener">Paper</a>
          <a href="https://galaxygeneralrobotics.github.io/scalevla/" target="_blank" rel="noopener">Project</a>
          <a href="https://github.com/GalaxyGeneralRobotics/ScaleVLA" target="_blank" rel="noopener">Code</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system0">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/LIMMT.png" alt="LIMMT teaser" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill">ICML 2026</span>
          <span class="pub-sys-pill is-s0">System 0</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2606.06953" target="_blank" rel="noopener">LIMMT: Less is More for Motion Tracking</a></h3>
        <p class="pub-authors">Yu Guan*, Zekun Qi*, Chenghuai Lin, Xuchuan Chen, <strong>Dairu Liu</strong>, Wenyao Zhang, Jilong Wang, Xinqiang Yu, He Wang&dagger;, Li Yi&dagger;</p>
        <p class="pub-venue-full">International Conference on Machine Learning (ICML), 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2606.06953" target="_blank" rel="noopener">Paper</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system2">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/harness2_teaser.jpg" alt="Harness² pipeline overview" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill is-preprint">Preprint &middot; 2026</span>
          <span class="pub-sys-pill is-s2">System 2</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2611.41846" target="_blank" rel="noopener">Harness<sup>2</sup>: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation</a></h3>
        <p class="pub-authors">Zekai Li*, Jiayi Yu*, Jinlu Zhang*, Leyao Wei*, Xinze Liu*, Zekun Qi*, Yuxuan Wan, Luyang Niu, Sikai Liang, Ruixi Yu, Xuchuan Chen, Zhuo Cao, <strong>Dairu Liu</strong>, Yintianrun Zhang, YingSheng Zhang, He Wang&dagger;, Yizhou Wang&dagger;, Li Yi&dagger;</p>
        <p class="pub-venue-full">Preprint, 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2611.41846" target="_blank" rel="noopener">Paper</a>
          <a href="https://galaxygeneralrobotics.github.io/Harness-2/" target="_blank" rel="noopener">Project</a>
          <a href="https://github.com/GalaxyGeneralRobotics/Harness-2" target="_blank" rel="noopener">Code</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system1">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/alv_teaser.jpg" alt="ALV progressive Action-Language-Vision overview" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill is-preprint">Preprint &middot; 2026</span>
          <span class="pub-sys-pill is-s1">System 1</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2611.37854" target="_blank" rel="noopener">ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision</a></h3>
        <p class="pub-authors">Zhuo Cao*, Yingsheng Zhang*, Zekun Qi*, Xuchuan Chen, Zekai Li, <strong>Dairu Liu</strong>, Ruixi Yu, Luyang Niu, He Wang&dagger;, Li Yi&dagger;</p>
        <p class="pub-venue-full">Preprint, 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2611.37854" target="_blank" rel="noopener">Paper</a>
          <a href="https://galaxygeneralrobotics.github.io/alv/" target="_blank" rel="noopener">Project</a>
          <a href="https://github.com/GalaxyGeneralRobotics/ALV" target="_blank" rel="noopener">Code</a>
        </div>
      </div>
    </article>

    <article class="pub-card" data-category="system2">
      <div class="pub-media">
        <img src="{{ base_path }}/images/teasers/physrsi_teaser.jpg" alt="PhysRSI-eval overview" loading="lazy">
      </div>
      <div class="pub-body">
        <div class="pub-meta-row">
          <span class="pub-venue-pill is-preprint">Preprint &middot; 2026</span>
          <span class="pub-sys-pill is-s2">System 2</span>
        </div>
        <h3 class="pub-title"><a href="https://arxiv.org/abs/2610.26848" target="_blank" rel="noopener">Where is Physical RSI capability from? An Observational Scaling Law of LLM-as-policy</a></h3>
        <p class="pub-authors">Zekai Li*, Jiayi Yu*, Jinlu Zhang*, Luyang Niu*, Zekun Qi*, Jun Zheng, Xuchuan Chen, <strong>Dairu Liu</strong>, Yintianrun Zhang, He Wang&dagger;, Li Yi&dagger;</p>
        <p class="pub-venue-full">Preprint, 2026.</p>
        <div class="pub-links">
          <a href="https://arxiv.org/abs/2610.26848" target="_blank" rel="noopener">Paper</a>
          <a href="https://physrsi-eval.github.io/" target="_blank" rel="noopener">Project</a>
        </div>
      </div>
    </article>
  </div>
</section>

<section id="news" class="home-section">
  <div class="section-header">
    <h2>News</h2>
  </div>
  <ul class="news-list">
    <li><time>2026.12</time><span>Released <strong>Harness<sup>2</sup></strong>, automating the training of robotic harnesses for fine-grained manipulation.</span></li>
    <li><time>2026.11</time><span>Released <strong>ALV</strong>, a progressive Action&ndash;Language&ndash;Vision framework for humanoid whole-body intelligence.</span></li>
    <li><time>2026.11</time><span>Released <strong>ScaleVLA</strong>, scaling Vision-Language-Action models to 552B parameters.</span></li>
    <li><time>2026.10</time><span>Released <strong>PhysRSI-eval</strong>, studying physical recursive self-improvement and observational scaling of LLM policies.</span></li>
    <li><time>2026.09</time><span>Awarded the <strong>National Scholarship</strong>.</span></li>
    <li><time>2026.09</time><span>Released our technical report on <strong>GPT-6 Astra as Embodied Policies</strong>.</span></li>
    <li><time>2026.08</time><span><strong>EscapeCraft-4D</strong> is accepted to <strong>EMNLP 2026</strong>.</span></li>
    <li><time>2026.06</time><span><strong>HumanTracker</strong> is accepted to <strong>ECCV 2026</strong>.</span></li>
    <li><time>2026.05</time><span><strong>LIMMT</strong> is accepted to <strong>ICML 2026</strong>.</span></li>
    <li><time>2026.02</time><span><strong>Humanoid-GPT</strong> is accepted to <strong>CVPR 2026</strong>.</span></li>
    <li><time>2025.12</time><span>Started my research internship at <strong>GALBOT</strong>.</span></li>
    <li><time>2025.05</time><span>Released our work on <strong>Visual Abstract Thinking</strong>.</span></li>
    <li><time>2024.09</time><span>Awarded the <strong>National Scholarship</strong>.</span></li>
  </ul>
</section>

<section id="experience" class="home-section">
  <div class="section-header">
    <h2>Experience &amp; Background</h2>
  </div>
  <div class="bento-grid">
    <div class="bento-card">
      <h3>Research Experience</h3>
      <div class="timeline-item">
        <div class="timeline-head">
          <span class="timeline-org">GALBOT</span>
          <span class="timeline-date">Dec 2025 &ndash; Present</span>
        </div>
        <p class="timeline-role">Research Intern &middot; Beijing, China</p>
        <p class="timeline-desc">Advised by Prof. <a href="https://ericyi.github.io" target="_blank" rel="noopener">Li Yi</a> and Prof. <a href="https://hughw19.github.io" target="_blank" rel="noopener">He Wang</a>. Working on humanoid S2&ndash;S1 VLA/WAM policies, S0 AstraBrain-WBC whole-body control, and human egocentric data.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-head">
          <span class="timeline-org">THUNLP &vert; AIR, Tsinghua University</span>
          <span class="timeline-date">Apr 2024 &ndash; Jan 2026</span>
        </div>
        <p class="timeline-role">Research Intern &middot; Beijing, China</p>
        <p class="timeline-desc">Advised by Prof. <a href="https://lpeng.net" target="_blank" rel="noopener">Peng Li</a> and Prof. <a href="https://nlp.csai.tsinghua.edu.cn/~ly/" target="_blank" rel="noopener">Yang Liu</a>. Studied multimodal reasoning via Visual Abstract Thinking (VAT) and time-aware cross-modal perception (EscapeCraft-4D).</p>
      </div>
    </div>

    <div class="bento-card">
      <h3>Education &amp; Honors</h3>
      <div class="timeline-item">
        <div class="timeline-head">
          <span class="timeline-org">Peking University</span>
          <span class="timeline-date">2027 &ndash; 2032 (exp.)</span>
        </div>
        <p class="timeline-role">Incoming Ph.D. in Computer Science</p>
        <p class="timeline-desc">CFCS / <a href="https://pku-epic.github.io" target="_blank" rel="noopener">EPIC Lab</a>, School of Computer Science. Advised by Prof. <a href="https://hughw19.github.io" target="_blank" rel="noopener">He Wang</a>.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-head">
          <span class="timeline-org">Nankai University</span>
          <span class="timeline-date">2023 &ndash; 2027 (exp.)</span>
        </div>
        <p class="timeline-role">B.Eng. in Software Engineering &middot; Tianjin, China</p>
      </div>
      <ul class="awards-list">
        <li><strong>National Scholarship</strong><span>2026</span></li>
        <li><strong>National Scholarship</strong><span>2024</span></li>
      </ul>
    </div>
  </div>
</section>
