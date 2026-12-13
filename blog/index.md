---
layout: page
title: Writing
title_zh: 文章
excerpt: "Essays and notes by Jin Shang."
---
<ul class="post-list">
{% for post in site.categories.blog %}{% unless post.hidden %}
<li class="post-row">
  <a class="post-title" href="{{ post.url }}">{% include post-title.html post=post %}</a>
  <time class="post-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
</li>
{% endunless %}{% endfor %}
</ul>
