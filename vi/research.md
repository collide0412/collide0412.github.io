---
layout: page
title: Nghiên cứu
lang: vi
translation_url: /research/
description: Bài báo và nghiên cứu về an toàn mạng, phân tích lưu lượng và đo lường mạng.
permalink: /vi/research/
image: /assets/images/social-card.png
---

<nav class="section-nav" aria-label="Các mục nghiên cứu">
  <a href="#publications">Bài báo</a>
  <a href="#current-directions">Hướng nghiên cứu</a>
  <a href="#course-projects">Đồ án</a>
</nav>

<section id="publications" class="content-section" aria-labelledby="publications-title">
  <header class="section-heading">
    <div>
      <h2 id="publications-title">Bài báo</h2>
    </div>
    <p>Liên kết tiêu đề để xem thông tin trên Google Scholar.</p>
  </header>

  <div class="research-list">
    <article class="research-item">
      <header>
        <h3 lang="en"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=AITJapYAAAAJ&amp;citation_for_view=AITJapYAAAAJ:u-x6o8ySG0sC">A Configurable Rule-Based Platform for Attack-Triggered PCAP Segmentation and Session-Level Multi-Protocol Feature Extraction</a></h3>
        <p class="project-meta">Applied Sciences, 16(21), 10907 (2026)</p>
      </header>
      <p>E Choi, SM Heo, DT Anh, J Heo, TQ Dang và M Choi.</p>
    </article>

    <article class="research-item">
      <header>
        <h3 lang="en"><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=AITJapYAAAAJ&amp;citation_for_view=AITJapYAAAAJ:u5HHmVD_uO8C">A Deep Learning-Based Mapping Application for Satellite Imagery</a></h3>
        <p class="project-meta">한국콘텐츠학회 종합학술대회 논문집, 307-308 (2025)</p>
      </header>
      <p>DT Anh, E Choi, TQ Dang và M Choi.</p>
    </article>
  </div>
</section>

<section id="current-directions" class="content-section" aria-labelledby="current-directions-title">
  <header class="section-heading">
    <div>
      <h2 id="current-directions-title">Hướng nghiên cứu</h2>
    </div>
    <p>Các dự án hiện tại về an toàn mạng và đo lường mạng.</p>
  </header>

  <div class="research-list">
    {% for project in site.data.projects %}
      {% if project.featured %}
      <article id="project-{{ project.title | slugify }}" class="research-item">
        <header>
          <h3>{{ project.title_vi | default: project.title }}</h3>
          <p class="project-meta"><span>{{ project.category_vi | default: project.category }}</span><span>{{ project.status_vi | default: project.status }}</span></p>
        </header>
        <p>{{ project.summary_vi | default: project.summary }}</p>
        {% if project.approach_vi %}<p><strong>Cách thực hiện</strong> · {{ project.approach_vi }}</p>{% endif %}
      </article>
      {% endif %}
    {% endfor %}
  </div>
</section>

<section id="course-projects" class="content-section" aria-labelledby="course-projects-title">
  <header class="section-heading">
    <div>
      <h2 id="course-projects-title">Đồ án</h2>
    </div>
    <p>Một số dự án tôi thực hiện trong thời gian học đại học.</p>
  </header>

  <div class="research-list">
    <article class="research-item">
      <header>
        <h3>Hệ thống điểm danh tự động bằng nhận diện khuôn mặt</h3>
        <p class="project-meta">Đồ án đại học, trưởng nhóm, <time datetime="2022-10">Tháng 10/2022</time> đến <time datetime="2023-04">tháng 4/2023</time></p>
      </header>
      <p>Xây dựng bản mẫu điểm danh bằng Python và OpenCV, đồng thời điều phối việc triển khai và kiểm thử cùng nhóm.</p>
    </article>

    <article class="research-item">
      <header>
        <h3>Dự đoán kết quả học tập của sinh viên</h3>
        <p class="project-meta">Đồ án đại học, trưởng nhóm, <time datetime="2023-10">Tháng 10/2023</time> đến <time datetime="2024-05">tháng 5/2024</time></p>
      </header>
      <p>Áp dụng các phương pháp khai phá dữ liệu để tìm hiểu kết quả học tập và một số yếu tố liên quan như trình độ học vấn của phụ huynh và việc chuẩn bị cho kỳ thi.</p>
    </article>
  </div>
</section>

<p><a href="{{ '/vi/portfolio/#selected-work' | relative_url }}">Xem các dự án và kỹ năng</a></p>
