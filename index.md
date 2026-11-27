---
layout: page
title: Posts by theme
permalink: /
---
{%- assign posts_by_theme = site.posts | group_by: "theme" -%}
{%- if site.posts.size == 0 %}
No posts yet.
{%- endif %}

{% for theme in site.data.themes -%}
{%- assign group = posts_by_theme | where: "name", theme.slug | first -%}
{%- if group %}
<h2 id="{{ theme.slug }}">{{ theme.name }}</h2>
<ul class="post-list">
  {%- for post in group.items %}
  <li>
    <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
    <h3><a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
  </li>
  {%- endfor %}
</ul>
{%- endif %}
{%- endfor %}

<p class="rss-subscribe">Subscribe <a href="{{ "/feed.xml" | relative_url }}">via RSS</a></p>
