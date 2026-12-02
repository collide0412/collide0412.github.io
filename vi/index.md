---
layout: home
title: Hồ sơ cá nhân
lang: vi
translation_url: /
description: Hồ sơ cá nhân của Trần Quốc Đăng, học viên cao học tại Đại học Quốc gia Chungbuk.
permalink: /vi/
image: /assets/images/social-card.png
---

<section class="hero-section" aria-labelledby="hero-title">
  <div class="site-container hero-grid">
    <div class="hero-copy">
      <p class="eyebrow">Portfolio cá nhân</p>
      <h1 id="hero-title">Tran Quoc Dang</h1>
      <p class="hero-role">Học viên cao học ngành Kỹ thuật Thông tin và Truyền thông</p>
      <p class="hero-summary">Tôi đang học cao học tại Đại học Quốc gia Chungbuk. Công việc của tôi tập trung vào đo lường mạng, phân tích gói tin và ứng dụng học máy trong phát hiện xâm nhập.</p>
      <div class="hero-actions">
        <a class="button-link button-link-primary" href="#work">Dự án tiêu biểu</a>
        <a class="button-link button-link-secondary" href="{{ '/vi/research/' | relative_url }}">Nghiên cứu</a>
        <a class="button-link button-link-secondary" href="#web-projects">Dự án</a>
      </div>
      <ul class="profile-links" aria-label="Liên kết cá nhân">
        <li><a href="https://github.com/{{ site.github_username }}">GitHub <span aria-hidden="true">↗</span></a></li>
        <li><a href="https://www.linkedin.com/in/{{ site.linkedin_username }}/">LinkedIn <span aria-hidden="true">↗</span></a></li>
        <li><a href="https://scholar.google.com/citations?user=AITJapYAAAAJ&amp;hl=vi">Google Scholar <span aria-hidden="true">↗</span></a></li>
        <li><a href="mailto:{{ site.email }}">Email</a></li>
      </ul>
    </div>

    <aside class="focus-panel" aria-labelledby="focus-title">
      <p class="panel-label" id="focus-title">Đang thực hiện</p>
      <ul class="focus-list">
        <li>
          <span class="focus-index" aria-hidden="true">01</span>
          <div>
            <strong>Phát hiện xâm nhập trên nhiều bộ dữ liệu</strong>
            <p>Kiểm thử mô hình trên CIC-IDS-2017 và CIC-IDS-2018.</p>
          </div>
        </li>
        <li>
          <span class="focus-index" aria-hidden="true">02</span>
          <div>
            <strong>Phân tích gói tin</strong>
            <p>Xây dựng công cụ xử lý PCAP và trích xuất đặc trưng luồng mạng.</p>
          </div>
        </li>
        <li>
          <span class="focus-index" aria-hidden="true">03</span>
          <div>
            <strong>Đo lường mạng</strong>
            <p>Đo thông lượng, độ trễ, jitter và mất gói trên Linux.</p>
          </div>
        </li>
      </ul>
    </aside>
  </div>
</section>

<section class="section-block section-tinted web-projects-section" id="web-projects" aria-labelledby="web-projects-title">
  <div class="site-container">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Sản phẩm web</p>
        <h2 id="web-projects-title">Dự án</h2>
      </div>
      <p>Một số dự án web và kỹ thuật tôi đã tham gia.</p>
    </div>

    {% assign web_projects = site.data.projects | where_exp: "project", "project.live_url" %}
    <div class="project-grid web-project-grid">
      {% for project in web_projects %}
      <article class="project-card project-card-showcase">
        <div class="project-meta">
          <span>{{ project.category_vi | default: project.category }}</span>
          <span>{{ project.status_vi | default: project.status }}</span>
        </div>
        <h3>{{ project.title_vi | default: project.title }}</h3>
        <p>{{ project.summary_vi | default: project.summary }}</p>
        {% if project.technologies %}
        <ul class="tag-list" aria-label="Công nghệ sử dụng">
          {% for technology in project.technologies %}
          <li>{{ technology }}</li>
          {% endfor %}
        </ul>
        {% endif %}
        <a class="button-link button-link-primary" href="{{ project.live_url | relative_url }}">Xem dự án <span aria-hidden="true">↗</span></a>
      </article>
      {% endfor %}
    </div>
  </div>
</section>

<section class="section-block" id="work" aria-labelledby="work-title">
  <div class="site-container">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Một số công việc</p>
        <h2 id="work-title">Nghiên cứu và kỹ thuật</h2>
      </div>
      <p>Các dự án tôi đang thực hiện và đã tham gia.</p>
    </div>

    {% assign featured_projects = site.data.projects | where: "featured", true %}
    <div class="project-grid">
      {% for project in featured_projects limit:4 %}
      <article class="project-card">
        <div class="project-meta">
          <span>{{ project.category_vi | default: project.category }}</span>
          <span>{{ project.status_vi | default: project.status }}</span>
        </div>
        <h3>{{ project.title_vi | default: project.title }}</h3>
        <p>{{ project.summary_vi | default: project.summary }}</p>
        {% if project.technologies %}
        <ul class="tag-list" aria-label="Công nghệ sử dụng">
          {% for technology in project.technologies limit:5 %}
          <li>{{ technology }}</li>
          {% endfor %}
        </ul>
        {% endif %}
        {% if project.repository_url %}
        <a class="text-link" href="{{ project.repository_url }}">Mã nguồn <span aria-hidden="true">↗</span></a>
        {% endif %}
        {% if project.live_url %}
        <a class="text-link" href="{{ project.live_url | relative_url }}">Mở website <span aria-hidden="true">↗</span></a>
        {% endif %}
      </article>
      {% endfor %}
    </div>
    <p class="section-action"><a class="text-link" href="{{ '/vi/portfolio/' | relative_url }}">Xem hồ sơ và kỹ năng →</a></p>
  </div>
</section>

<section class="section-block section-tinted" id="about" aria-labelledby="about-title">
  <div class="site-container two-column">
    <div>
      <p class="eyebrow">Giới thiệu</p>
      <h2 id="about-title">Về tôi</h2>
    </div>
    <div class="prose-stack">
      <p>Tôi đang học ngành Kỹ thuật Thông tin và Truyền thông tại Đại học Quốc gia Chungbuk. Trước đó, tôi học ngành Tin học và Kỹ thuật Máy tính tại VNU International School.</p>
      <p>Công việc hiện tại của tôi gồm phân tích lưu lượng mạng, thử nghiệm mô hình phát hiện xâm nhập và xây dựng công cụ xử lý dữ liệu gói tin.</p>
    </div>
  </div>
</section>

<section class="section-block" aria-labelledby="capabilities-title">
  <div class="site-container">
    <div class="section-heading compact-heading">
      <div>
        <p class="eyebrow">Chuyên môn</p>
        <h2 id="capabilities-title">Kỹ năng</h2>
      </div>
    </div>
    <div class="capability-grid">
      <article>
        <h3>Lập trình và dữ liệu</h3>
        <p>C, C++, Python, SQL, shell và xử lý dữ liệu bằng notebook.</p>
      </article>
      <article>
        <h3>Mạng và hệ thống</h3>
        <p>TCP/IP, UDP, Linux, socket, bắt gói tin và đo hiệu năng.</p>
      </article>
      <article>
        <h3>An toàn mạng và học máy</h3>
        <p>Phát hiện xâm nhập, phát hiện DDoS, XGBoost và đánh giá mô hình.</p>
      </article>
    </div>
  </div>
</section>

<section class="section-block section-bordered" id="background" aria-labelledby="background-title">
  <div class="site-container">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Kinh nghiệm và học vấn</p>
        <h2 id="background-title">Quá trình học tập và làm việc</h2>
      </div>
    </div>
    <div class="background-grid">
      <div>
        <h3 class="subsection-title">Kinh nghiệm</h3>
        <ol class="timeline">
          <li class="timeline-item">
            <div class="item-meta"><span>Tháng 3/2025–nay</span><span>Hàn Quốc</span></div>
            <h4>Học viên nghiên cứu cao học</h4>
            <p>Phòng thí nghiệm EASW, Đại học Quốc gia Chungbuk</p>
          </li>
          <li class="timeline-item">
            <div class="item-meta"><span>Tháng 3–9/2023</span><span>Việt Nam</span></div>
            <h4>Thực tập sinh kỹ thuật dữ liệu</h4>
            <p>Viettel IDC</p>
          </li>
        </ol>
      </div>
      <div>
        <h3 class="subsection-title">Học vấn</h3>
        <ol class="timeline">
          <li class="timeline-item">
            <div class="item-meta"><span>Tháng 3/2025–nay</span></div>
            <h4>Kỹ thuật Thông tin và Truyền thông</h4>
            <p>Chương trình thạc sĩ, Đại học Quốc gia Chungbuk</p>
          </li>
          <li class="timeline-item">
            <div class="item-meta"><span>Tháng 10/2020–8/2024</span></div>
            <h4>Tin học và Kỹ thuật Máy tính</h4>
            <p>VNU International School, Đại học Quốc gia Hà Nội</p>
          </li>
        </ol>
      </div>
    </div>
    <p class="section-action"><a class="text-link" href="{{ '/vi/portfolio/' | relative_url }}">Xem hồ sơ đầy đủ →</a></p>
  </div>
</section>

<section class="contact-section" id="contact" aria-labelledby="contact-title">
  <div class="site-container contact-grid">
    <div>
      <p class="eyebrow">Liên hệ</p>
      <h2 id="contact-title">Trao đổi công việc</h2>
      <p>Liên hệ với tôi qua email nếu bạn muốn trao đổi về công việc hoặc hợp tác.</p>
    </div>
    <div class="contact-actions">
      <a class="button-link button-link-primary" href="mailto:{{ site.email }}">Email cho Tran Quoc Dang</a>
      <a class="text-link" href="https://www.linkedin.com/in/{{ site.linkedin_username }}/">LinkedIn <span aria-hidden="true">↗</span></a>
    </div>
  </div>
</section>
