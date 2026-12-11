---
layout: page
permalink: /archive/
title: Lưu trữ bài viết
---

<div class="archive-page-nav">
  <a href="{{ site.baseurl }}/">← Về trang chủ</a>
  <a href="{{ site.baseurl }}/categories/">🏷️ Xem theo chủ đề</a>
  <a href="{{ site.baseurl }}/search/">🔍 Tìm kiếm bài viết</a>
</div>

<div id="archives">
  {% assign postsByYear = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
  {% if postsByYear.size > 0 %}
    {% for yearGroup in postsByYear %}
      <div class="archive-year-group">
        <h2 class="archive-year-head">📁 Năm {{ yearGroup.name }} <span class="archive-count">({{ yearGroup.items.size }} bài viết)</span></h2>
        <div class="archive-list">
          {% for post in yearGroup.items %}
            <article class="archive-item-card">
              <div class="archive-item-main">
                <h3><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a></h3>
                {% if post.categories.size > 0 %}
                  <div class="post-tags" style="margin: 8px 0 0 0;">
                    {% for category in post.categories %}
                      <a href="{{ site.baseurl }}/categories/#{{ category | slugize }}">#{{ category }}</a>
                    {% endfor %}
                  </div>
                {% endif %}
              </div>
              <div class="archive-item-meta">
                <span class="archive-date">🗓️ {{ post.date | date: "%d/%m/%Y" }}</span>
                <a href="{{ site.baseurl }}{{ post.url }}" class="archive-read-btn">Đọc bài viết →</a>
              </div>
            </article>
          {% endfor %}
        </div>
      </div>
    {% endfor %}
  {% else %}
    <div style="text-align: center; padding: 40px 20px;">
      <p style="color: #94a3b8; font-size: 16px;">Hiện chưa có bài viết nào trong kho lưu trữ.</p>
      <a href="{{ site.baseurl }}/" class="btn btn-primary">← Về trang chủ</a>
    </div>
  {% endif %}
</div>
