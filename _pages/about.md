---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am currently a master's student in Artificial Intelligence at The Hong Kong University of Science and Technology (HKUST). I received my bachelor's degree in Data Science and Big Data Technology from Southern University of Science and Technology (SUSTech). I am actively seeking Ph.D. opportunities for Fall 2027.


# 🔥 News
- *2026.12*: &nbsp;Our paper, Suppression or Relocation? Safe-Anchored Relocation for LLM Unlearning, has been accepted at ICLR 2027. Thanks to all collaborators.
- *2026.05*: &nbsp;Our paper, Bayesian Gated Non-Negative Contrastive Learning, has been accepted by ICML 2026. Thanks to all collaborators.

# 📝 Publications 

<div class='paper-box'>
<div class='paper-box-image'>
  <a href="images/sar.png"><img src="images/sar.png" alt="How Safe-Anchored Relocation redistributes probability to reference tokens compared with suppression alone" width="100%"></a>
</div>
<div class='paper-box-text' markdown="1">

[Suppression or Relocation? Safe-Anchored Relocation for LLM Unlearning](https://openreview.net/forum?id=d943RAfDAV)

**Peng Cui**, Xiaotian Lin, Hongcheng Gao, Luqing Wang, Yuyu Luo, Lijie Hu

**ICLR 2027**
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/500x300.png' alt="Bayesian Gated Non-Negative Contrastive Learning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Bayesian Gated Non-Negative Contrastive Learning

**Peng Cui**\*, Jiahao Zhang\*, Lijie Hu

**ICML 2026**
</div>
</div>

# 🎖 Honors and Awards

# 📖 Educations
- *2025.09 - 2026.10*, M.S., Artificial Intelligence, The Hong Kong University of Science and Technology (HKUST).
- *2021.09 - 2025.06*, B.S., Data Science and Big Data Technology, Southern University of Science and Technology (SUSTech).

# 💻 Internships

{% comment %}
<span class='anchor' id='-projects'></span>

# Projects

<div class='paper-box project-box'><div class='paper-box-image'><div class='project-placeholder' aria-label="Project image placeholder"></div></div>
<div class='paper-box-text' markdown="1">

[DiffFake: Difficulty-Aware Data Selection for AI-Generated Image Detection](/files/projects/difffake/report.pdf)

Built on FerretNet, this project studies Local Pixel Dependency statistics and Mahalanobis distance for selecting difficult real/fake samples in AI-generated image detection.
</div>
</div>
{% endcomment %}
