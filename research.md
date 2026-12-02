---
layout: page
title: Research
eyebrow: Publications and projects
lang: en
translation_url: /vi/research/
description: Publications, current research directions in network security, packet processing, and network measurement, with notes on earlier course projects.
permalink: /research/
image: /assets/images/social-card.png
---

<section class="content-section" aria-labelledby="publications-title">
  <header class="section-heading">
    <div>
      <p class="eyebrow">Published work</p>
      <h2 id="publications-title">Publications</h2>
    </div>
    <p>Publication details are linked to their records on Google Scholar.</p>
  </header>

  <div class="research-list">
    <article class="research-item">
      <header>
        <p class="project-meta">Applied Sciences &middot; 16(21), 10907 &middot; 2026</p>
        <h3><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=AITJapYAAAAJ&amp;citation_for_view=AITJapYAAAAJ:u-x6o8ySG0sC">A Configurable Rule-Based Platform for Attack-Triggered PCAP Segmentation and Session-Level Multi-Protocol Feature Extraction</a></h3>
      </header>
      <p>E Choi, SM Heo, DT Anh, J Heo, TQ Dang, and M Choi.</p>
    </article>

    <article class="research-item">
      <header>
        <p class="project-meta">한국콘텐츠학회 종합학술대회 논문집 &middot; 307-308 &middot; 2025</p>
        <h3><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=AITJapYAAAAJ&amp;citation_for_view=AITJapYAAAAJ:u5HHmVD_uO8C">A Deep Learning-Based Mapping Application for Satellite Imagery</a></h3>
      </header>
      <p>DT Anh, E Choi, TQ Dang, and M Choi.</p>
    </article>
  </div>
</section>

<section class="content-section" aria-labelledby="current-directions-title">
  <header class="section-heading">
    <div>
      <p class="eyebrow">In progress</p>
      <h2 id="current-directions-title">Current directions</h2>
    </div>
    <p>Current projects in network measurement and traffic analysis.</p>
  </header>

  <div class="research-list">
    {% for project in site.data.projects %}
      {% if project.featured %}
      <article class="research-item">
        <header>
          <p class="project-meta">{{ project.category }} &middot; {{ project.status }}</p>
          <h3>{{ project.title }}</h3>
        </header>
        <p>{{ project.summary }}</p>
        {% if project.approach %}<p><strong>Current approach:</strong> {{ project.approach }}</p>{% endif %}
      </article>
      {% endif %}
    {% endfor %}
  </div>
</section>

<section class="content-section" aria-labelledby="course-projects-title">
  <header class="section-heading">
    <div>
      <p class="eyebrow">Earlier student work</p>
      <h2 id="course-projects-title">Course projects</h2>
    </div>
    <p>Two projects completed during my undergraduate studies.</p>
  </header>

  <div class="research-list">
    <article class="research-item">
      <header>
        <p class="project-meta">Earlier course project &middot; Team lead &middot; <time datetime="2022-10">October 2022</time> - <time datetime="2023-04">April 2023</time></p>
        <h3>Automatic attendance system based on face recognition</h3>
      </header>
      <p>Built a Python and OpenCV prototype for face-based attendance, coordinating implementation and testing with a project team.</p>
    </article>

    <article class="research-item">
      <header>
        <p class="project-meta">Earlier course project &middot; Team lead &middot; <time datetime="2023-10">October 2023</time> - <time datetime="2024-05">May 2024</time></p>
        <h3>Predictive modelling for student performance</h3>
      </header>
      <p>Applied data-mining methods to explore student performance and factors such as parental education and test preparation.</p>
    </article>
  </div>
</section>

<p><a href="{{ '/portfolio/#selected-work' | relative_url }}">See my projects and skills</a></p>
