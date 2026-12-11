---
layout: page
permalink: /categories/
title: Chủ đề bài viết
---

<div class="archive-page-nav">
  <a href="{{ site.baseurl }}/">← Về trang chủ</a>
  <a href="{{ site.baseurl }}/archive/">📚 Lưu trữ bài viết</a>
  <a href="{{ site.baseurl }}/search/">🔍 Tìm kiếm bài viết</a>
</div>

<div id="archives">
{% for category in site.categories %}
  <div class="archive-year-group">
    {% capture category_name %}{{ category | first }}{% endcapture %}
    <a name="{{ category_name | slugize }}" id="{{ category_name | slugize }}"></a>
    <h2 class="archive-year-head">🏷️ Chủ đề: {{ category_name }} <span class="archive-count">({{ site.categories[category_name].size }} bài viết)</span></h2>
    <div class="archive-list">
      {% for post in site.categories[category_name] %}
        <article class="archive-item-card">
          <div class="archive-item-main">
            <h3><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a></h3>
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
</div>