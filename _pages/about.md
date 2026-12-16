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

# 👀 Short Bio

I am a Ph.D. student in <a href="https://cs.whu.edu.cn/">School of Computer Science at Wuhan University</a>, advised by <a href="https://marswhu.github.io/">Prof. Mang Ye</a>. My research interests include machine learning and its applications in computer vision, currently focusing on **continual learning** and **multimodal large language models**. If you are interested in collaborating with me, always feel free to contact me through e-mail or <a href="images/wechat.jpg">Wechat</a> :)


# 🔥 News
- *2026.10*: &nbsp;🎉🎉 One paper is accepted by **IEEE TPAMI**!
- *2026.09*: &nbsp;🎉🎉 One paper is accepted by **NeurIPS 2026**!
- *2026.05*: &nbsp;🎉🎉 I am honored to receive the **ICML 2026 Golden Reviewer** award!
- *2026.04*: &nbsp;🎉🎉 One paper is accepted by **ICML 2026**!
- *2025.11*: &nbsp;🎉🎉 One paper is accepted by **IEEE TMM**!
- *2025.10*: &nbsp;🎉🎉 I am honored to receive the **National Scholarship**!
- *2025.04*: &nbsp;🎉🎉 One paper is accepted by **IJCAI 2025**!

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TPAMI 2026</div><img src='images/CIGRE.png' alt="Overview of CIGRE dynamic geometric alignment and cross-camera identity consolidation" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Camera-Incremental Person Re-Identification via Geometric Representation Evolution](https://ieeexplore.ieee.org/abstract/document/11733344/)

Mang Ye, Shipeng Zhang, **Wuxuan Shi**, Zhijie Lu, Xingyu Gao, He Li

[**Code**](https://github.com/Shipeng-Zhang/TPAMI-CIReID)
- A camera-incremental person re-identification framework that preserves global feature geometry while consolidating recurring identities across newly deployed cameras.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026</div><img src='images/PRISM.png' alt="Overview of PRISM spectral pruning and orthogonal reconstruction for merging task-specific LoRA adapters" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[PRISM: Spectral Pruning and Reconstruction for Parameter-Efficient Model Merging of MLLMs](https://openreview.net/pdf/4ad1d954113586ca411e71df63078a74e39b2db6.pdf)

**Wuxuan Shi**, Haotian Chen, He Li, Qiang Yang, Mang Ye

[**Code**](https://github.com/ShiWuxuan/PRISM)
- A data-free framework for parameter-efficient MLLM model merging that spectrally prunes low-energy noise and orthogonally reconstructs high-energy task updates.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/LCC.png' alt="Overview of the proposed lifelong clothes-changing person re-identification framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Towards Realistic Lifelong Re-identification: Identity Recurrence with Changing Clothes](https://openreview.net/forum?id=R16bvfNfld)

**Wuxuan Shi\***, Zhijie Lu\*, He Li, Mang Ye

[**Code**](https://github.com/joyner-7/LCC_ReID)
- Introducing a realistic lifelong cloth-changing person re-identification setting with recurring identities, identity-clothing disentanglement, and dynamic identity-anchor alignment.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCAI 2025</div><img src='images/PKA.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Prototype-guided knowledge propagation with adaptive learning for lifelong person re-identification](https://www.ijcai.org/proceedings/2025/651)

Zhijie Lu\*, **Wuxuan Shi\***, He Li, Mang Ye

[**Code**](https://github.com/joyner-7/IJCAI2025-PKA) <strong><span class='show_paper_citations' data='p5jF5dAAAAAJ:Tyk-4Ss8FVUC'></span></strong>
- A lifelong person re-identification method with prototype improved triplet loss and dynamic weight updates.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2025</div><img src='images/GIFT.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Synthetic Data is an Elegant GIFT for Continual Vision-Language Models](https://arxiv.org/pdf/2503.04229)

Bin Wu\*, **Wuxuan Shi\***, Jinqiao Wang, Mang Ye

[**Code**](https://github.com/Luo-Jiaming/GIFT_CL) <strong><span class='show_paper_citations' data='p5jF5dAAAAAJ:zYLM7Y9cAGgC'></span></strong>
- Using synthetic data to help VLMs achieve a better balance between maintaining generalization capabilities and learning downstream tasks.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='images/PRL.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Prospective Representation Learning for Non-Exemplar Class-Incremental Learning](https://openreview.net/pdf?id=ZtDARpmbun)

**Wuxuan Shi**, Mang Ye

 <strong><span class='show_paper_citations' data='p5jF5dAAAAAJ:IjCSPb-OGe4C'></span></strong>
- Prepare the model for handling conflicts of old and new classes in advance.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2023</div><img src='images/PRAKA.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Prototype Reminiscence and Augmented Asymmetric Knowledge Aggregation for Non-Exemplar Class-Incremental Learning](http://openaccess.thecvf.com/content/ICCV2023/papers/Shi_Prototype_Reminiscence_and_Augmented_Asymmetric_Knowledge_Aggregation_for_Non-Exemplar_Class-Incremental_ICCV_2023_paper.pdf)

**Wuxuan Shi**, Mang Ye

[**Code**](https://github.com/ShiWuxuan/PRAKA) <strong><span class='show_paper_citations' data='p5jF5dAAAAAJ:2osOgNQ5qMEC'></span></strong>
- Improving class incremental learning without storing old task exemplars. 
</div>
</div>

- ``IEEE TMM 2025`` [Feature Dispersion Adaptation With Pre-Pooling Prototype for Continual Image Classification](https://ieeexplore.ieee.org/document/11250594), **Wuxuan Shi**, Mang Ye, Wei Yu, Bo Du.
- ``ACM MM 2022`` [Symmetric Uncertainty-Aware Feature Transmission for Depth Super-Resolution](https://arxiv.org/pdf/2306.00386), **Wuxuan Shi**, Mang Ye, Bo Du.

<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. -->

# 📖 Educations
- *2022.09 - now*, Ph.D. candidate, School of Computer Science, Wuhan University. 
- *2018.09 - 2022.06*, Undergraduate, School of Computer Science, Wuhan University.

# 🙇 Services
- *Conference reviewer*: CVPR, ECCV, NeurIPS, ICLR, ICML, etc. 
- *Journal reviewer*: TIP.

<!--# 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) 

# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->
