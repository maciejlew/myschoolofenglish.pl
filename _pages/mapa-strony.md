---
layout: page
title: "Mapa strony"
description: "Mapa strony My School of English: spis wszystkich podstron oraz wpisów na blogu, pogrupowanych według roku."
keywords: mapa strony, spis treści, My School of English, Bytom
permalink: /mapa-strony.html
redirect_from: /mapa-strony
type: AboutPage
date: "2026-11-21 12:00:00"
breadcrumbs:
  - url: /
    title: "My School Of English"
    type: AboutPage
  - url: page.url
    title: page.title
    type: AboutPage
---

<section class="ms-section ms-section--subtle">
<div class="ms-container">
<div class="ms-sitemap">

<div class="ms-sitemap__groups">

<div class="ms-sitemap__group">
<h2>Strona główna</h2>
<ul>
<li><a href="{{ '/' | relative_url }}">O szkole</a></li>
</ul>
</div>

{%- for column in site.footer_columns %}
<div class="ms-sitemap__group">
<h2>{{ column.title | escape }}</h2>
<ul>
{%- for path in column.pages %}
{%- assign my_page = site.pages | where: "path", path | first %}
{%- if my_page.title and my_page.url != page.url %}
<li><a href="{{ my_page.url | relative_url }}">{{ my_page.title | escape }}</a></li>
{%- endif %}
{%- endfor %}
</ul>
</div>
{%- endfor %}

</div>

<div class="ms-sitemap__archive">
<h2>Blog – wszystkie wpisy</h2>
<p><a href="{{ '/blog/' | relative_url }}">Przejdź do bloga</a>, aby przeszukać wpisy lub wybrać rok.</p>

{%- assign ms_years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
<div class="ms-sitemap__years">
{%- for year in ms_years %}
<div class="ms-sitemap__year">
<h3>{{ year.name }}</h3>
<ul>
{%- for post in year.items %}
<li><a href="{{ post.url | relative_url }}">{% include wcag-language-of-parts.html text=post.title whole=post.title_lang parts=post.title_en_parts %}</a></li>
{%- endfor %}
</ul>
</div>
{%- endfor %}
</div>
</div>

</div>
</div>
</section>
