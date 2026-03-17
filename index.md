---
layout: default
title: false
---

<div class="page-header">
  <span class="eyebrow">Most Recent</span>
  <h1>Blood and Ink</h1>
  <hr class="gold-rule">
</div>

<ul class="entry-list">
  {% for post in site.posts limit:5 %}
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

<div class="home-intro">
  <p>This is the journal of a Praenomen of the Dominion — kept in the habit of a mortal life that no longer applies, and maintained out of a conviction that precision matters more now, not less. The entries are written in-character. Below each one, a ruled divider marks where the mask comes off and the mechanical notes begin.</p>
  <p>If you arrived here because you play the same game: you are welcome. If you arrived here some other way: you are also welcome, though some of it will not make sense and that is fine.</p>
  <p><a href="{{ '/entries/' | relative_url }}">Browse all entries &rarr;</a></p>
</div>
