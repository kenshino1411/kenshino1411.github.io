---
layout: page
title: Tìm kiếm bài viết
permalink: /search/
---

<div id="search-container">
    <input type="text" id="search-input" placeholder="Nhập từ khóa tìm kiếm bài viết...">
    <ul id="results-container"></ul>
</div>

<script src="{{ site.baseurl }}/assets/simple-jekyll-search.min.js" type="text/javascript"></script>

<script>
    SimpleJekyllSearch({
    searchInput: document.getElementById('search-input'),
    resultsContainer: document.getElementById('results-container'),
    searchResultTemplate: '<li><h1><a href="{url}">{title}</a></h1><span>🗓️ {date}</span></li>',
    json: '{{ site.baseurl }}/search.json'
    });
</script>
