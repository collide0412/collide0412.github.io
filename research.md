---
layout: page
title: Research
lang: en
translation_url: /vi/research/
description: Publications and current research in network security, traffic analysis, and measurement.
permalink: /research/
image: /assets/images/social-card.png
---

<nav class="section-nav" aria-label="Research sections">
  <a href="#publications">Publications</a>
  <a href="#current-directions">Current directions</a>
  <a href="#course-projects">Course projects</a>
</nav>

<section id="publications" class="content-section" aria-labelledby="publications-title">
  <header class="section-heading">
    <div>
      <h2 id="publications-title">Publications</h2>
    </div>
    <p>Publication details are linked to their records on Google Scholar.</p>
  </header>

  <div class="research-list">
    <article class="research-item">
      <header>
        <h3 lang="en"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=AITJapYAAAAJ&amp;citation_for_view=AITJapYAAAAJ:u-x6o8ySG0sC">A Configurable Rule-Based Platform for Attack-Triggered PCAP Segmentation and Session-Level Multi-Protocol Feature Extraction</a></h3>
        <p class="project-meta">Applied Sciences, 16(21), 10907 (2026)</p>
      </header>
      <p>E Choi, SM Heo, DT Anh, J Heo, TQ Dang, and M Choi.</p>
    </article>

    <article class="research-item">
      <header>
        <h3 lang="en"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=AITJapYAAAAJ&amp;citation_for_view=AITJapYAAAAJ:u5HHmVD_uO8C">A Deep Learning-Based Mapping Application for Satellite Imagery</a></h3>
        <p class="project-meta">한국콘텐츠학회 종합학술대회 논문집, 307-308 (2025)</p>
      </header>
      <p>DT Anh, E Choi, TQ Dang, and M Choi.</p>
    </article>
  </div>
</section>

<section id="current-directions" class="content-section" aria-labelledby="current-directions-title">
  <header class="section-heading">
    <div>
      <h2 id="current-directions-title">Current directions</h2>
    </div>
    <p>Current projects in network measurement and traffic analysis.</p>
  </header>

  <div class="research-list">
    {% for project in site.data.projects %}
      {% if project.featured %}
      <article id="project-{{ project.title | slugify }}" class="research-item">
        <header>
          <h3>{{ project.title }}</h3>
          <p class="project-meta"><span>{{ project.category }}</span><span>{{ project.status }}</span></p>
        </header>
        <p>{{ project.summary }}</p>
        {% if project.approach %}<p><strong>Current approach:</strong> {{ project.approach }}</p>{% endif %}
      </article>
      {% endif %}
    {% endfor %}
  </div>
</section>

<section id="course-projects" class="content-section" aria-labelledby="course-projects-title">
  <header class="section-heading">
    <div>
      <h2 id="course-projects-title">Course projects</h2>
    </div>
    <p>Two projects completed during my undergraduate studies.</p>
  </header>

  <div class="research-list">
    <article class="research-item">
      <header>
        <h3>Automatic attendance system based on face recognition</h3>
        <p class="project-meta">Undergraduate course project, team lead, <time datetime="2022-10">October 2022</time> to <time datetime="2023-04">April 2023</time></p>
      </header>
      <p>Built a Python and OpenCV prototype for face-based attendance, coordinating implementation and testing with a project team.</p>
    </article>

    <article class="research-item">
      <header>
        <h3>Predictive modelling for student performance</h3>
        <p class="project-meta">Undergraduate course project, team lead, <time datetime="2023-10">October 2023</time> to <time datetime="2024-05">May 2024</time></p>
      </header>
      <p>Applied data-mining methods to explore student performance and factors such as parental education and test preparation.</p>
    </article>
  </div>
</section>

<p><a href="{{ '/portfolio/#selected-work' | relative_url }}">See my projects and skills</a></p>
