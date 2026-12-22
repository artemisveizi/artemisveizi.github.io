---
layout: home
---

<div class="intro">

<div class="intro-text" markdown="1">

## Hi! I'm Artemis.

I'm an engineer in Apple's Machine Learning Research Group working on [MLX](https://github.com/ml-explore/mlx), and an M.S. student in Computer Science (Artificial Intelligence) at Stanford University. Previously, I worked in Apple's Silicon Engineering Group, and earned my B.S.E. in Electrical and Computer Engineering (Computer Systems) from Princeton University. My work and research focus on machine learning efficiency and evaluation.

</div>

<figure class="intro-photo">
  <button type="button" class="photo-flip" aria-pressed="false">
    <span class="photo-card">
      <span class="photo-face photo-front">
        <picture>
          <source srcset="{{ '/assets/img/artemis-thesis.webp' | relative_url }}" type="image/webp">
          <img src="{{ '/assets/img/artemis-thesis.jpg' | relative_url }}"
               width="1600" height="2064" decoding="async"
               alt="Artemis Veizi holding her bound Princeton senior thesis, &ldquo;Towards Machine Learning for Network Optimization: Buffer Sizing via Reinforcement Learning&rdquo;, beside the Princeton tiger statue.">
        </picture>
      </span>
      <span class="photo-face photo-back" aria-hidden="true">
        <img src="{{ '/assets/img/artemis-mountain.jpg' | relative_url }}"
             width="1588" height="2048" decoding="async"
             alt="Artemis Veizi smiling in a red hooded down jacket on a snowy mountain ridge under a clear blue sky.">
      </span>
    </span>
  </button>
</figure>

</div>

<script src="{{ '/assets/js/intro-photo.js' | relative_url }}" defer></script>

{%- assign recent_notes = site.notes | sort: "date" | reverse -%}
{%- assign shown = 0 -%}

<section class="home-notes">
  <div class="home-notes-head">
    <h2>Notes</h2>
    <a class="home-notes-all" href="{{ '/notes/' | relative_url }}">All notes &rarr;</a>
  </div>
  <ul class="home-notes-list">
  {%- for note in recent_notes -%}
    {%- unless note.draft -%}
      {%- if shown < 3 -%}
        {%- assign shown = shown | plus: 1 -%}
        {%- if note.external_url -%}
          {%- assign item_href = note.external_url -%}
        {%- else -%}
          {%- assign item_href = note.url | relative_url -%}
        {%- endif -%}
    <li class="home-note-row">
      <a class="home-note-title" href="{{ item_href }}">{{ note.title | escape }}</a>
      {%- if note.kind or note.date -%}
      <span class="note-item-meta">
        {%- if note.kind -%}<span class="note-kind">{{ note.kind | escape }}</span>{%- endif -%}
        {%- if note.date -%}<time datetime="{{ note.date | date_to_xmlschema }}">{{ note.date | date: "%b %Y" }}</time>{%- endif -%}
      </span>
      {%- endif -%}
    </li>
      {%- endif -%}
    {%- endunless -%}
  {%- endfor -%}
  </ul>
</section>

You can reach me at `aveizi (at) stanford (dot) edu`, or find me on
[LinkedIn](https://www.linkedin.com/in/artemisveizi/) and
[GitHub](https://github.com/artemisveizi).
