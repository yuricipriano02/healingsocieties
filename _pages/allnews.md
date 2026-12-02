---
title: "News"
layout: page
permalink: /allnews.html
---

# News

<div class="allnews-grid" markdown="0">
{% for article in site.data.news %}
<article class="allnews-card">
  <a class="allnews-card-image" href="{{ article.url }}" aria-label="Read: {{ article.headline }}">
    <img src="{{ article.image }}" alt="{{ article.image_alt | escape }}" loading="lazy">
  </a>
  <div class="allnews-card-content">
    <span class="allnews-card-date">{{ article.date }}</span>
    <h2><a href="{{ article.url }}">{{ article.headline }}</a></h2>
    <a class="allnews-card-readmore" href="{{ article.url }}">Read story <span aria-hidden="true">→</span></a>
  </div>
</article>
{% endfor %}
</div>
