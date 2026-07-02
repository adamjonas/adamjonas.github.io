---
layout: page
title: "Bitcoin &amp; open-source development"
permalink: /bitcoin/
---

Writing on Bitcoin Core development: CoreDev retrospectives, open-source funding, testing, and the culture of decentralized development.

<div class="entries-list">
  {%- for entry in site.posts -%}
    {%- if entry.categories contains 'bitcoin' -%}
      {% include entry.html %}
    {%- endif -%}
  {%- endfor -%}
</div>
