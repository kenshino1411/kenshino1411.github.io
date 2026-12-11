---
layout: page
permalink: /archive/
title: Lưu trữ bài viết
---

<div id="archives">
  <section id="archive">
    <div class="archive-group">
      {% for post in site.posts %}
        {% unless post.next %}
        <ul style="list-style-type: none; padding-left: 0;">
        {% else %}
          {% capture year %}{{ post.date | date: '%Y' }}{% endcapture %}
          {% capture nyear %}{{ post.next.date | date: '%Y' }}{% endcapture %}
          {% if year != nyear %}
          </ul>
          <h2 style="text-align: left; color: #38bdf8; margin-top: 30px; border-bottom: 1px solid rgba(56, 189, 248, 0.2); padding-bottom: 8px;">Năm {{ post.date | date: '%Y' }}</h2>
          <ul style="list-style-type: none; padding-left: 0;">
          {% endif %}
        {% endunless %}
        <li style="padding: 10px 0; border-bottom: 1px solid rgba(148, 163, 184, 0.08); display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px;">
          <a href="{{ site.baseurl }}{{ post.url }}" style="font-weight: 500; font-size: 16px;">
            {% if post.title and post.title != "" %}{{ post.title }}{% else %}{{ post.excerpt | strip_html }}{% endif %}
          </a>
          <span style="color: #94a3b8; font-size: 13px;">🗓️ {{ post.date | date: "%d/%m/%Y" }}</span>
        </li>
      {% endfor %}
      </ul>
    </div>
  </section>
</div>
