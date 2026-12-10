---
layout: default
title: tags
---

{% capture tags %}
  {% for tag in site.tags %}
    {{ tag[0] }}
  {% endfor %}
{% endcapture %}
{% assign sortedtags = tags | split:' ' | sort %}

<!-- <div class="tags-container">
  {% for tag in sortedtags %}
  <div class="tag-bg">
      <a class="tag-block" href="tags/{{ tag }}.html">
          <h1>{{ tag }}</h1>
      </a>
  </div>
  {% endfor %}
</div> -->

{% for tag in sortedtags %}
  <a href="tags/{{ tag }}.html">{{ tag }}</a>
{% endfor %}