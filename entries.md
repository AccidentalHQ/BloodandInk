---
layout: page
title: Entries
eyebrow: Archive
permalink: /entries/
---

<ul class="entry-list">
  {% for post in site.posts %}
  <li>
    <div class="entry-meta">
      {% if post.entry_number %}
      <span class="entry-num">Entry {{ post.entry_number }}</span>
      {% endif %}
      <a class="entry-link" href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% if post.in_game_date %}
      <span class="entry-date-small">{{ post.in_game_date }}</span>
      {% endif %}
    </div>
    <p class="entry-excerpt">{{ post.excerpt | strip_html | truncatewords: 35 }}</p>
  </li>
  {% endfor %}
</ul>
