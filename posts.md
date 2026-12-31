---
layout: page
title: Posts
permalink: /posts/
---

<div class="home">

  <ul class="post-list">
    {% for post in site.posts %}
      <li>
        <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>

        <h2>
          <a class="post-link" href="{{ post.url | relative_url }}">{% if post.display_title %}{{ post.display_title }}{% else %}{{ post.title | escape }}{% endif %}</a>
        </h2>
      </li>
    {% endfor %}
  </ul>

</div>
