---
layout: page
title: Notes
permalink: /notes/
---

<p class="notes-intro">Research notes, rough ideas, and selected prior work.</p>

{%- assign sorted_notes = site.notes | sort: "date" | reverse -%}
{%- assign visible_count = 0 -%}

<ul class="notes-list">
{%- for note in sorted_notes -%}
  {%- unless note.draft -%}
  {%- assign visible_count = visible_count | plus: 1 -%}
  {%- if note.external_url -%}
    {%- assign item_href = note.external_url -%}
  {%- else -%}
    {%- assign item_href = note.url | relative_url -%}
  {%- endif -%}
  <li class="note-item">
    <div class="note-item-head">
      <a class="note-item-title" href="{{ item_href }}">{{ note.title | escape }}</a>
      {%- if note.kind or note.date -%}
      <span class="note-item-meta">
        {%- if note.kind -%}<span class="note-kind">{{ note.kind | escape }}</span>{%- endif -%}
        {%- if note.date -%}<time datetime="{{ note.date | date_to_xmlschema }}">{{ note.date | date: "%b %Y" }}</time>{%- endif -%}
      </span>
      {%- endif -%}
    </div>
    {%- if note.summary -%}
    <p class="note-item-summary">{{ note.summary | escape }}</p>
    {%- endif -%}
    {%- if note.pdf or note.code -%}
    <p class="note-item-links">
      {%- if note.pdf -%}<a href="{{ note.pdf | relative_url }}">PDF</a>{%- endif -%}
      {%- if note.pdf and note.code -%} &middot; {%- endif -%}
      {%- if note.code -%}<a href="{{ note.code }}">Code</a>{%- endif -%}
    </p>
    {%- endif -%}
  </li>
  {%- endunless -%}
{%- endfor -%}
</ul>

{%- if visible_count == 0 -%}
<p class="notes-empty">Notes coming soon.</p>
{%- endif -%}
